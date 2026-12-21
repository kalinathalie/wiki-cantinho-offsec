# 3. Permissões: quem pode fazer o quê

## O problema que elas resolvem

Uma empresa não quer que só os Domain Admins façam tudo. O helpdesk precisa redefinir senhas; o time de servidores precisa gerenciar os computadores de uma OU; um sistema de RH precisa criar usuários. O AD resolve isso com **delegação**: dá-se a um grupo um direito específico sobre um conjunto específico de objetos.

Essa flexibilidade é a origem da maior família de ataques a AD. Delegações são criadas às pressas, por assistentes, por instaladores de produtos, e raramente são revistas. O resultado são direitos amplos demais nas mãos de grupos grandes demais.

## O descritor de segurança

Todo objeto carrega um **descritor de segurança** (*Security Descriptor*), guardado no atributo `nTSecurityDescriptor`:

<figure><img src="../../.gitbook/assets/ad-fig-11.svg" alt="O que há dentro do descritor de segurança de um objeto"><figcaption><p>O que há dentro do descritor de segurança de um objeto</p></figcaption></figure>

- **Owner (dono):** tem sempre o direito implícito de alterar a DACL. Quem **cria** um objeto vira dono dele.
- **DACL:** a lista de **ACEs** (*Access Control Entries*). Cada ACE concede ou nega um direito a um SID.
- **SACL:** define o que gera registro de auditoria. Não concede nada.

## Anatomia de uma ACE

{% code title="Uma ACE, campo a campo" %}
```
Tipo        : Allow                        ← concede (Allow) ou nega (Deny)
Trustee     : BR\Helpdesk                  ← QUEM recebe o direito (guardado como SID)
Direito     : ExtendedRight                ← O QUE pode fazer
ObjectType  : User-Force-Change-Password   ← EM QUÊ: um atributo ou operação específica
Herdada     : True                         ← veio de um contêiner acima (uma OU)
Aplica-se a : objetos do tipo "user"       ← só vale para filhos deste tipo
```
{% endcode %}

Leia toda ACE como uma frase: **o Trustee pode fazer o Direito sobre o ObjectType deste objeto**. No exemplo: *o grupo Helpdesk pode forçar a troca de senha deste usuário*.

Quando o `ObjectType` está vazio, o direito vale para o objeto inteiro, o que é bem mais amplo.

## Como o sistema decide

{% code title="A lógica de uma verificação de acesso (simplificada)" %}
```
função pode_acessar(token, objeto, direito_pedido):

    se token contém o SID do Owner e direito_pedido é ler/alterar a DACL:
        permitir                              # o dono nunca fica trancado para fora

    concedido = vazio
    para cada ACE da DACL, na ordem:          # as ACEs Deny vêm antes
        se o SID da ACE está no token:        # o usuário OU qualquer grupo dele
            se ACE é Deny e cobre o direito_pedido:
                negar
            se ACE é Allow:
                concedido += direitos da ACE

    permitir se concedido cobre direito_pedido; senão negar
```
{% endcode %}

Dois pontos desta lógica viram técnica:

- **A comparação é com o token inteiro.** Basta que *um* dos seus grupos, por mais indireto que seja, apareça em uma ACE.
- **Os direitos se somam.** Não é preciso achar uma ACE que dê tudo; várias pequenas podem bastar.

## Os tipos de direito

| Direito | O que permite | Amplitude |
|---|---|---|
| **GenericAll** | Tudo sobre o objeto | Total |
| **GenericWrite** | Escrever em quase todos os atributos | Muito ampla |
| **WriteProperty** em um atributo | Escrever só naquele atributo | Depende do atributo |
| **WriteDacl** | Reescrever a DACL | Vira GenericAll |
| **WriteOwner** | Tornar-se dono | Vira WriteDacl |
| **AllExtendedRights** | Todas as operações especiais | Ampla |
| **ExtendedRight** específico | Uma operação especial | Pontual |
| **ReadProperty** em atributo confidencial | Ler um atributo que nem todos leem | Pontual |
| **CreateChild / DeleteChild** | Criar ou apagar objetos dentro do contêiner | Sobre o contêiner |

Os **direitos estendidos** são operações que não são "escrever um atributo": redefinir senha, replicar o diretório, ler uma senha gerenciada.

<figure><img src="../../.gitbook/assets/ad-fig-12.svg" alt="A escada dos direitos. Cada degrau permite conceder a si mesmo o seguinte"><figcaption><p>A escada dos direitos. Cada degrau permite conceder a si mesmo o seguinte</p></figcaption></figure>

{% hint style="warning" %}
**Erro comum**

"WriteDacl e WriteOwner não são perigosos, porque não dão acesso a nada." Eles dão acesso a **tudo**, em dois passos. Na enumeração, trate-os como GenericAll.
{% endhint %}

### Na prática: listar quem tem direito de replicação

O direito de replicar o diretório (a base do DCSync, capítulo [1](o-diretorio.md)) é um direito estendido concedido sobre o **objeto do domínio**. Para ver quem o tem, o **SharpADWS** traz a pergunta pronta. Ele é um binário .NET que lê o diretório pelo ADWS (porta 9389) em vez de LDAP, o que o deixa menos visível do que as ferramentas clássicas (capítulo [12](../as-defesas/operando-sob-defesa.md)).

```powershell
SharpADWS.exe DCSync -action list
```

{% code title="SharpADWS classifica cada ACE; a que importa vem como Critical" %}
```
Severity              : Critical
ObjectDN              : DC=br,DC=acme,DC=local
AccessControlType     : Allow
ActiveDirectoryRights : ExtendedRight
ObjectType            : DS-Replication-Get-Changes-All
Trustee               : svc-backup
IsInherited           : False
```
{% endcode %}

Domain Controllers e Administrators aparecem na mesma lista, como `Info`: são os donos legítimos do direito. Qualquer outro nome é uma conta que consegue pedir os segredos do domínio. Os comandos do DCSync estão no capítulo [15](../o-metodo-do-atacante/extracao-de-credenciais.md).

## O mesmo direito, objetos diferentes

Um direito não significa nada sem o tipo do objeto. `GenericWrite` sobre um grupo, sobre um usuário e sobre um computador são três coisas completamente diferentes:

| Objeto alvo | O que `GenericWrite` deixa escrever | No que isso se transforma |
|---|---|---|
| **Grupo** | O atributo `member` | Você entra no grupo |
| **Usuário** | `msDS-KeyCredentialLink`, `servicePrincipalName`, `scriptPath` e outros | Você se autentica como o usuário, ou executa código no logon dele |
| **Computador** | `msDS-AllowedToActOnBehalfOfOtherIdentity`, `msDS-KeyCredentialLink` | Você vira administrador daquela máquina |
| **GPO** | O conteúdo da política | Você executa código onde a GPO se aplica |
| **OU** | Os filhos e as ACEs herdadas | Você controla o que está dentro |
| **Objeto do domínio** (com WriteDacl) | A DACL do domínio | Você concede a si mesmo o direito de replicação |

A Parte III (capítulo [16](../o-metodo-do-atacante/de-uma-permissao-a-um-acesso.md)) detalha cada conversão. Por ora, fixe o método: **para cada direito que você encontrar, pergunte "sobre que tipo de objeto?" e "que atributo isso me deixa alterar?"**.

## Herança

Permissões definidas em um contêiner podem descer para o que está dentro dele.

<figure><img src="../../.gitbook/assets/ad-fig-13.svg" alt="Uma ACE colocada na OU é copiada, como &quot;herdada&quot;, para os objetos dentro dela"><figcaption><p>Uma ACE colocada na OU é copiada, como "herdada", para os objetos dentro dela</p></figcaption></figure>

Consequências:

- Um direito sobre uma **OU** costuma valer para **todos os objetos dela**, presentes e futuros.
- **Mover um objeto** para outra OU troca as ACEs herdadas. Um usuário que você não controla pode passar a ser controlável se for movido para uma OU onde você tem direitos.
- A herança pode ser **bloqueada** em um objeto. É o que protege as contas privilegiadas, como se verá a seguir.

Nas saídas das ferramentas, o campo `IsInherited : True` indica que o direito veio de cima. Suba a árvore para achar a origem.

## Todo mundo pode ler as permissões

Por padrão, **qualquer usuário autenticado pode ler o descritor de segurança de quase todos os objetos**. Isso é necessário para o AD funcionar, e é o que torna a enumeração tão poderosa:

- você não precisa de privilégio para descobrir quem controla o quê;
- você não precisa comprometer uma conta para saber o que ela poderia fazer;
- todo o mapa de caminhos de ataque está disponível desde o primeiro minuto.

{% code title="Como uma ferramenta mostra uma ACE interessante" %}
```
ObjectDN              : CN=SRV-FILES,OU=Servidores,DC=br,DC=acme,DC=local   ← o ALVO
AceType               : AccessAllowed
ActiveDirectoryRights : ListChildren, ReadProperty, GenericWrite           ← o DIREITO
ObjectAceType         : None                                               ← vale para o objeto inteiro
InheritanceFlags      : None
IdentityReferenceName : bruno                                              ← QUEM tem o direito
IdentityReferenceDomain : br.acme.local
IdentityReferenceClass  : user

Leitura: "bruno tem GenericWrite sobre o computador SRV-FILES".
```
{% endcode %}

### Na prática: ler ACLs em massa

Duas ferramentas, três perguntas. O **SharpADWS** (apresentado acima) lê as ACLs pelo ADWS e classifica cada ACE por gravidade. O **PowerView**, script PowerShell de enumeração que consulta por LDAP, tem duas funções: `Find-InterestingDomainAcl` varre o domínio atrás de direitos de modificação em mãos de contas fora do padrão, e `Get-DomainObjectAcl` lê a ACL de um objeto que você escolhe.

```powershell
# SharpADWS: montar o cache de contas (nome e SID) e listar as ACLs de todos os usuários
SharpADWS.exe Cache
SharpADWS.exe Acl -user > user_acls.txt
# PowerView: o que um usuário ou grupo pode modificar, em todo o domínio
Find-InterestingDomainAcl -ResolveGUIDs | ?{$_.IdentityReferenceName -match 'Gerentes'}
# PowerView: a ACL de um objeto, com o SID de cada ACE traduzido em nome
Get-DomainObjectAcl -Identity AdminsServidores -ResolveGUIDs | ForEach-Object {$_ | Add-Member NoteProperty 'IdentityName' $(Convert-SidToName $_.SecurityIdentifier);$_} | ?{$_.IdentityName -match 'Gerentes'}
```

Repita a busca para **cada grupo** da conta (a associação recursiva do capítulo [1](o-diretorio.md)), não só para o nome do usuário: Ana não aparece em ACE nenhuma, mas `Gerentes` aparece. A opção `-ResolveGUIDs` troca os GUIDs de `ObjectAceType` por nomes legíveis.

{% hint style="warning" %}
**Rastro**

As funções do PowerView leem por LDAP a ACL de todos os objetos, um volume de consultas que as defesas de identidade costumam notar. O SharpADWS faz a mesma leitura por um canal quase sem monitoramento, e por isso é a primeira escolha.
{% endhint %}

## Contas protegidas: AdminSDHolder

Se as ACEs são tão fáceis de bagunçar, como o AD protege as contas mais importantes? Com um mecanismo que **reescreve** as permissões delas periodicamente.

<figure><img src="../../.gitbook/assets/ad-fig-14.svg" alt="A cada 60 minutos, o processo SDProp restaura a DACL dos objetos protegidos"><figcaption><p>A cada 60 minutos, o processo SDProp restaura a DACL dos objetos protegidos</p></figcaption></figure>

Isso tem dois lados:

- **Defesa:** uma ACE colocada diretamente em um Domain Admin some em até uma hora. E, como a herança é bloqueada, direitos dados na OU não chegam a essas contas.
- **Ataque:** quem consegue alterar a DACL do **próprio AdminSDHolder** ganha uma permissão que é **reaplicada sozinha** sobre todas as contas privilegiadas. É uma forma clássica de persistência.

Objetos protegidos têm o atributo `adminCount = 1`.

### Na prática: ver os objetos protegidos e a ACL do AdminSDHolder

Duas perguntas valem a pena: quais objetos estão sob proteção, e quem tem direitos sobre o modelo. A primeira é um filtro pelo atributo `adminCount`, que tanto o módulo ActiveDirectory quanto o PowerView aceitam. A segunda é a leitura de ACL de sempre, apontada para o objeto AdminSDHolder.

```powershell
# objetos protegidos: módulo ActiveDirectory e PowerView
Get-ADObject -LDAPFilter '(adminCount=1)' | select name,objectclass
Get-DomainObject -LDAPFilter '(adminCount=1)' | select name,samaccounttype
# quem tem direitos sobre o AdminSDHolder (PowerView)
Get-DomainObjectAcl -Identity "CN=AdminSDHolder,CN=System,DC=br,DC=acme,DC=local" -ResolveGUIDs | ForEach-Object {$_ | Add-Member NoteProperty 'IdentityName' $(Convert-SidToName $_.SecurityIdentifier);$_} | select IdentityName,ActiveDirectoryRights
```

Uma ACE ali em nome de uma conta comum não tem explicação legítima: é a marca da persistência descrita no capítulo [18](../o-metodo-do-atacante/persistencia-e-dominancia.md). E um detalhe sobre a primeira lista: o `adminCount` não volta a zero quando a conta sai do grupo protegido, então ela pode trazer ex-administradores.

## De permissões a caminhos

Sozinha, uma ACE raramente leva ao objetivo. O que leva é uma **cadeia**: um direito dá acesso a um objeto, que tem um direito sobre outro, e assim por diante.

<figure><img src="../../.gitbook/assets/ad-fig-15.svg" alt="Um caminho de ataque é uma sequência de relações. Nenhuma delas, isolada, parece grave"><figcaption><p>Um caminho de ataque é uma sequência de relações. Nenhuma delas, isolada, parece grave</p></figcaption></figure>

Lendo a figura: Ana é membro de um grupo que controla outro grupo, que é administrador de um servidor onde uma Domain Admin tem sessão. Cada relação, isolada, é "normal". Juntas, formam um caminho de usuária comum a Domain Admin.

É exatamente esse grafo que o **BloodHound** monta: os objetos são nós, as relações (membro de, GenericAll, admin local, sessão) são arestas, e a ferramenta procura o caminho mais curto entre o que você tem e o que você quer.

## Resumo do capítulo

{% hint style="success" %}
**Em uma frase**

Cada objeto guarda a lista de quem pode fazer o quê com ele, e todos podem ler essa lista. Um direito só tem significado junto com o tipo do objeto, e os ataques são cadeias de direitos pequenos.
{% endhint %}
