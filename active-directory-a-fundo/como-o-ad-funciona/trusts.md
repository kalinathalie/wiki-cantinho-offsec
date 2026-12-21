# 9. Trusts: as fronteiras entre domínios e florestas

## O problema que eles resolvem

A Acme comprou uma empresa. Os funcionários da empresa comprada precisam abrir arquivos nos servidores da Acme, mas as contas deles estão em outro AD. Recriar todas as contas é caro; a alternativa é fazer um AD **aceitar as identidades do outro**. Essa relação é um **trust**.

Quase tudo neles se explica por três perguntas: **em que direção** a confiança vai, **até onde** ela se estende, e **o que é filtrado** na travessia.

## Direção: o acesso anda ao contrário da confiança

<figure><img src="../../.gitbook/assets/ad-fig-45.svg" alt="Se A confia em B, são os usuários de B que acessam os recursos de A"><figcaption><p>Se A confia em B, são os usuários de B que acessam os recursos de A</p></figcaption></figure>

É a parte que mais confunde, então vale uma frase para decorar: **"quem confia abre a porta"**. O domínio que confia é o que está exposto. Um trust pode ser de uma via ou de duas (bidirecional).

## Transitividade: até onde a confiança se estende

<figure><img src="../../.gitbook/assets/ad-fig-46.svg" alt="Em um trust transitivo, a confiança atravessa o intermediário"><figcaption><p>Em um trust transitivo, a confiança atravessa o intermediário</p></figcaption></figure>

- **Transitivo:** a confiança se propaga pela cadeia.
- **Não transitivo:** vale só entre os dois domínios do trust.

## Os tipos de trust

| Tipo | Liga | Criado | Direção | Transitivo |
|---|---|---|---|---|
| **Parent-Child** | Domínio pai e filho, na mesma floresta | Automaticamente | Duas vias | Sim |
| **Tree-Root** | A raiz da floresta e a raiz de outra árvore | Automaticamente | Duas vias | Sim |
| **Shortcut** | Dois domínios da mesma floresta, para encurtar caminho | Manualmente | Uma ou duas | Sim |
| **External** | Dois domínios de **florestas diferentes** | Manualmente | Uma ou duas | **Não** |
| **Forest** | As raízes de duas florestas | Manualmente | Uma ou duas | Sim, entre as duas florestas |

<figure><img src="../../.gitbook/assets/ad-fig-47.svg" alt="Dentro de uma floresta, tudo confia em tudo. Entre florestas, só o que foi criado de propósito"><figcaption><p>Dentro de uma floresta, tudo confia em tudo. Entre florestas, só o que foi criado de propósito</p></figcaption></figure>

A distinção entre **dentro da floresta** e **entre florestas** é a mais importante do capítulo, porque muda o que é filtrado.

## Do que um trust é feito

Criar um trust grava, **nos dois domínios**, um segredo compartilhado e os objetos que o representam:

{% code title="Como o trust com parceiro.local aparece dentro de br.acme.local" %}
```
1) O Trusted Domain Object (TDO)
distinguishedName : CN=parceiro.local,CN=System,DC=br,DC=acme,DC=local
objectClass       : trustedDomain
trustDirection    : 3  (duas vias)
trustAttributes   : (transitividade, filtragem de SID...)
                    ← é neste objeto que fica guardada a TRUST KEY

2) A conta de trust
sAMAccountName    : PARCEIRO$
                    ← uma conta de usuário cuja senha É a trust key
```
{% endcode %}

- A **trust key** é o segredo compartilhado. Ela existe nos DCs dos **dois** lados e é trocada automaticamente a cada 30 dias.
- A **conta de trust** (`NOMEDOOUTRO$`) é uma conta comum do domínio. Quem tem a chave dela consegue se autenticar como ela e é visto, do outro lado, como um **usuário autenticado qualquer**.

### Na prática: localizar o objeto de trust

O TDO é um objeto comum do diretório, e o **módulo ActiveDirectory** (o módulo PowerShell oficial da Microsoft) o encontra pela classe. Qualquer usuário autenticado pode listá-lo.

```powershell
Get-ADObject -LDAPFilter '(objectClass=trustedDomain)' | select name,objectguid
# os TDOs de outro domínio
Get-ADObject -LDAPFilter '(objectClass=trustedDomain)' -Server acme.local | select name,objectguid
```

Anote o GUID. Listar o objeto não revela a trust key, mas é por esse GUID que ela é pedida depois, por replicação, o que exige privilégio alto. Os comandos estão no capítulo [17](../o-metodo-do-atacante/atravessando-fronteiras.md).

## Como o Kerberos atravessa um trust

Um DC só emite tickets para serviços **do seu próprio domínio**. Para um serviço de outro domínio, ele emite uma **referência**: um TGT especial, cifrado com a trust key, que o cliente leva ao DC do outro lado.

<figure><img src="../../.gitbook/assets/ad-fig-48.svg" alt="Autenticação através de um trust. O passo 4 é o ticket de referência (inter-realm)"><figcaption><p>Autenticação através de um trust. O passo 4 é o ticket de referência (inter-realm)</p></figcaption></figure>

O passo 5 é onde tudo se decide. O DC de B recebe um ticket que **não foi ele que emitiu**. A única garantia de autenticidade é o ticket abrir com a trust key.

{% code title="O que o DC do domínio B faz com um TGT inter-realm (simplificado)" %}
```
1. Consigo abrir este ticket com a trust key?         não → recusa
2. Lê o PAC: usuário, grupos, SIDs extras
3. Aplica a filtragem de SIDs conforme o tipo do trust
       # é aqui que está toda a diferença entre "dentro" e "entre" florestas
4. Monta o PAC do service ticket com os SIDs que sobraram
5. Emite o service ticket
```
{% endcode %}

{% hint style="success" %}
**Em uma frase**

A trust key está para o trust como a chave do krbtgt está para o domínio: quem a possui fabrica o ticket de travessia e escreve o PAC que quiser. O que o outro lado aceita desse PAC depende da filtragem.
{% endhint %}

## SID History: a porta de serviço

Quando um usuário é migrado de um domínio para outro, ele ganha um SID novo. Para não perder os acessos antigos, o SID anterior é guardado no atributo **`sIDHistory`**. No ticket, ele aparece no campo **SIDs extras** do PAC, e os serviços o tratam como mais um grupo do usuário.

É um recurso legítimo de migração. Para o atacante, é o campo onde se escreve "**também sou membro deste grupo, lá do outro domínio**".

## Dentro da floresta: nada é filtrado

<figure><img src="../../.gitbook/assets/ad-fig-49.svg" alt="Travessia DENTRO da floresta. O SID extra chega intacto ao domínio de destino"><figcaption><p>Travessia DENTRO da floresta. O SID extra chega intacto ao domínio de destino</p></figcaption></figure>

Dentro de uma floresta, os domínios confiam plenamente uns nos outros: **os SIDs extras não são filtrados**. Quem controla um domínio filho (e portanto tem a trust key, ou a chave do krbtgt do filho) fabrica um ticket que diz "sou Enterprise Admin", e a raiz aceita.

Não há configuração errada aqui. É o desenho do produto. É a prova técnica de que **a fronteira de segurança é a floresta**.

## Entre florestas: a filtragem de SIDs

Entre florestas, o DC que recebe o ticket **remove SIDs** do PAC antes de usá-lo.

{% code title="A regra da filtragem de SIDs entre florestas (simplificada)" %}
```
para cada SID no PAC que chega pelo trust:

    se o SID não pertence à floresta de origem do trust:
        se RID < 1000:                        # grupos e contas embutidos: -500, -512, -519...
            REMOVE, sempre                    # não existe opção que mude isso
        se RID ≥ 1000:                        # grupos e contas criados pela organização
            se o SID History está habilitado neste trust:
                MANTÉM
            senão:
                REMOVE
```
{% endcode %}

| SID no ticket | O que acontece na fronteira da floresta |
|---|---|
| Domain Admins, Enterprise Admins, Administrators de outro domínio (**RID < 1000**) | **Sempre removidos** |
| Um grupo personalizado, como "AdminsDoProjeto" (**RID ≥ 1000**) | Passam **se** o SID History estiver habilitado naquele trust |
| Os SIDs reais do usuário, na floresta de origem | Passam |

Disso saem as duas situações possíveis ao atravessar uma floresta com a trust key:

1. **Você atravessa como você mesmo.** Sem SIDs privilegiados, o acesso do outro lado é só ao que foi **explicitamente concedido** às suas identidades.
2. **Com SID History habilitado, você pode se declarar membro de qualquer grupo personalizado** da outra floresta. Se esse grupo tiver privilégios, você os tem.

{% code title="Lendo as propriedades de um trust" %}
```
Name                    : parceiro.local
Direction               : BiDirectional      ← duas vias
IntraForest             : False              ← é ENTRE florestas: há filtragem
ForestTransitive        : True               ← é um trust do tipo Forest
SelectiveAuthentication : False              ← qualquer usuário do outro lado autentica
SIDFilteringQuarantined : False              ← não está em quarentena
SIDFilteringForestAware : True               ← em trust de floresta: SID History HABILITADO
```
{% endcode %}

| Propriedade | Como ler |
|---|---|
| `IntraForest = True` | Trust interno: sem filtragem |
| `SIDFilteringQuarantined = True` | Filtragem máxima: o SID History é descartado |
| `SIDFilteringForestAware = True` | Em um trust de floresta, o SID History foi habilitado |
| `SelectiveAuthentication = True` | Só quem recebeu a permissão "Allowed to Authenticate" em cada recurso consegue entrar |

### Na prática: ler os trusts e a filtragem de SIDs

A listagem acima é a saída do `Get-ADTrust`, do módulo ActiveDirectory. Um usuário comum consegue rodá-lo, e o parâmetro `-Server` faz a mesma pergunta a outro domínio ou a outra floresta. No **PowerView** (script PowerShell de enumeração), o `Get-ForestTrust` resume os trusts da floresta: origem, destino, tipo e direção.

```powershell
Get-ADTrust -Filter *
Get-ADTrust -Filter * -Server parceiro.local
# só os trusts de floresta que não estão em quarentena
Get-ADTrust -Filter {(ForestTransitive -eq $True) -and (SIDFilteringQuarantined -eq $False)}
Get-ForestTrust
```

Leia cada trust com a tabela acima. Um trust externo aparece com `IntraForest` e `ForestTransitive` em `False`.

### Na prática: procurar grupos que passam pela filtragem

Se o SID History está habilitado no trust, interessa saber quais grupos da outra floresta têm RID 1000 ou maior. O módulo ActiveDirectory filtra pelo próprio SID.

```powershell
# o SID do domínio de destino
Get-ADDomain -Identity parceiro.local | select DomainSID
# grupos com RID a partir de 1000: os que não são removidos sempre
Get-ADGroup -Filter 'SID -ge "<SID de parceiro.local>-1000"' -Server parceiro.local
```

A lista não diz onde cada grupo tem acesso; isso se descobre pelo nome, pela descrição e, no fim, tentando. O que fazer com um grupo desses, de posse da trust key, está no capítulo [17](../o-metodo-do-atacante/atravessando-fronteiras.md).

## Membros de fora: Foreign Security Principals

Como um administrador dá acesso, na prática, a alguém de outra floresta? A forma mais comum é colocá-lo em um **grupo Domain Local** (o único escopo que aceita membros externos, como visto no capítulo [1](o-diretorio.md)).

Quando isso acontece, o AD cria um objeto substituto no contêiner `ForeignSecurityPrincipals`, que guarda **só o SID** do membro externo. É o **FSP**.

<figure><img src="../../.gitbook/assets/ad-fig-50.svg" alt="Um Foreign Security Principal é o &quot;representante&quot; local de uma conta de outra floresta"><figcaption><p>Um Foreign Security Principal é o "representante" local de uma conta de outra floresta</p></figcaption></figure>

{% code title="Como os FSPs aparecem em uma listagem" %}
```
Name                                            ObjectClass
----                                            -----------
S-1-5-11                                        foreignSecurityPrincipal   ← Authenticated Users (identidade especial)
S-1-5-9                                         foreignSecurityPrincipal   ← Enterprise Domain Controllers
S-1-5-21-4444444444-5555555555-6666666666-500   foreignSecurityPrincipal   ← uma conta de OUTRA floresta
                                           └── RID 500: é o Administrator de algum domínio
```
{% endcode %}

Como ler: os SIDs curtos (`S-1-5-11`, `S-1-5-9`) são identidades especiais e existem em todo domínio. Um SID completo, de outro domínio, é um membro externo de verdade. O passo seguinte é descobrir **em que grupo** ele está.

A implicação de segurança é direta: se uma conta de fora é membro de um grupo privilegiado, **a segurança desta floresta passa a depender da segurança da outra**. Comprometer aquela conta lá é ganhar o privilégio aqui.

### Na prática: achar membros externos e os grupos em que estão

Com o módulo ActiveDirectory são dois passos: listar os FSPs e, para cada SID completo, procurar o grupo que o tem como membro. O PowerView junta os dois no `Find-ForeignGroup`, que devolve grupo e membro no mesmo registro.

```powershell
# 1. os FSPs de um domínio
Get-ADObject -Filter {objectClass -eq "foreignSecurityPrincipal"} -Server acme.local
# 2. em que grupo está um SID externo
Get-ADGroup -Filter * -Properties Member -Server acme.local | ?{$_.Member -match '<SID externo>'}
# os dois passos de uma vez, com o PowerView
Find-ForeignGroup
# 3. a quem pertence o SID: perguntar ao domínio de origem
Get-DomainUser -Domain parceiro.local | ?{$_.ObjectSid -eq '<SID externo>'}
```

Um SID terminado em `-500` dispensa o passo 3: é o Administrator do domínio de origem. Como usar a conta encontrada está no capítulo [17](../o-metodo-do-atacante/atravessando-fronteiras.md).

{% hint style="warning" %}
**Erro comum**

"Se não há FSPs, ninguém de fora tem acesso." FSPs só são criados quando o membro externo entra em um **grupo**. Um administrador também pode colocar o SID externo **direto em uma ACL**, e isso não cria FSP nenhum. Para achar esses casos, é preciso ler as ACLs do domínio procurando o SID.
{% endhint %}

### Na prática: procurar um SID externo nas ACLs

Aqui a pergunta se inverte: o que uma conta **sua** pode fazer na outra floresta? Como a conta não pertence ao domínio consultado, o filtro é pelo SID, e não pelo nome. É PowerView nos três comandos.

```powershell
# o SID da conta que você controla
Get-DomainUser -Identity bruno | select name,objectsid
# ACEs do outro domínio que citam esse SID
Get-DomainObjectAcl -Domain parceiro.local -ResolveGUIDs | ?{$_.SecurityIdentifier -match '<SID do bruno>'}
# visão geral: todas as permissões fora do padrão do outro domínio
Find-InterestingDomainAcl -ResolveGUIDs -Domain parceiro.local
```

A segunda consulta lê as ACLs de todos os objetos do domínio, então demora. Converter uma permissão achada assim em acesso é assunto dos capítulos [16](../o-metodo-do-atacante/de-uma-permissao-a-um-acesso.md) e [17](../o-metodo-do-atacante/atravessando-fronteiras.md).

## Florestas administrativas e Shadow Principals

Empresas maduras guardam as contas de administração em uma **floresta separada**, chamada *bastion* ou *red forest*, que gerencia a floresta de produção. A ideia é que as credenciais mais valiosas nunca existam na produção.

O mecanismo que permite isso é o **PAM trust**, com os **Shadow Principals**:

<figure><img src="../../.gitbook/assets/ad-fig-51.svg" alt="Um Shadow Principal é um objeto da floresta bastion que &quot;vale&quot; como um grupo da floresta de produção"><figcaption><p>Um Shadow Principal é um objeto da floresta bastion que "vale" como um grupo da floresta de produção</p></figcaption></figure>

{% code title="Um Shadow Principal no diretório da floresta bastion" %}
```
Name                    : prod-ShadowEnterpriseAdmin
member                  : {CN=admin-carla,CN=Users,DC=bastion,DC=local}       ← quem recebe o privilégio
msDS-ShadowPrincipalSid : S-1-5-21-7777777777-8888888888-9999999999-519      ← o grupo de produção representado
```
{% endcode %}

Funciona assim: quando um membro do Shadow Principal atravessa o trust, o SID do grupo de produção é acrescentado ao ticket dele. O trust é configurado para deixar isso passar.

Para a defesa, é um bom modelo: não há senha de Enterprise Admin na produção para roubar. Para o atacante, a conclusão é a inversa: **quem compromete a floresta bastion herda a produção**. E a bastion é tão segura quanto as contas que têm acesso a ela.

### Na prática: reconhecer um PAM trust e ler os Shadow Principals

Os Shadow Principals ficam na partição Configuration da floresta administrativa, em um contêiner próprio, e são lidos de dentro dela com o módulo ActiveDirectory. Do lado do trust, o indício é um trust de floresta sem quarentena, conferido dos dois lados.

```powershell
# na floresta administrativa: trusts de floresta sem quarentena
Get-ADTrust -Filter {(ForestTransitive -eq $True) -and (SIDFilteringQuarantined -eq $False)}
# a mesma pergunta, feita à floresta de produção
Get-ADTrust -Filter {(ForestTransitive -eq $True) -and (SIDFilteringQuarantined -eq $False)} -Server <floresta de produção>
# os Shadow Principals: quem é membro e qual SID da produção cada um representa
Get-ADObject -SearchBase ("CN=Shadow Principal Configuration,CN=Services," + (Get-ADRootDSE).configurationNamingContext) -Filter * -Properties * | select Name,member,msDS-ShadowPrincipalSid | fl
```

A saída do último comando é a listagem mostrada acima. Leia o RID no fim de `msDS-ShadowPrincipalSid` para saber o que o grupo vale (`519` é Enterprise Admins) e o campo `member` para saber qual conta comprometer. O uso desse acesso está no capítulo [17](../o-metodo-do-atacante/atravessando-fronteiras.md).

## "Não transitivo" não significa "isolado"

Um trust externo é não transitivo. A intuição diz: "um usuário de fora chega só até o domínio com quem tenho o trust, e para". Na prática, não é bem assim.

<figure><img src="../../.gitbook/assets/ad-fig-52.svg" alt="Um visitante pede ao domínio intermediário um TGT &quot;local&quot; e segue viagem pelo trust interno"><figcaption><p>Um visitante pede ao domínio intermediário um TGT "local" e segue viagem pelo trust interno</p></figcaption></figure>

A referência direta de `parceiro.local` para `acme.local` seria negada. Mas, depois do passo 3, o visitante não é mais "alguém de fora cruzando um trust externo": ele carrega um TGT emitido pelo próprio domínio intermediário. Daí para os outros domínios da floresta, os trusts são internos e transitivos.

O visitante não ganha privilégio com isso: chega como **usuário autenticado comum**. Mas ganha **alcance**: pode enumerar e atacar domínios que deveriam estar fora do seu campo de visão.

{% hint style="success" %}
**Em uma frase**

Dar um trust externo a um domínio da sua floresta é, na prática, dar acesso autenticado à floresta inteira.
{% endhint %}

## Confiança que não está nos trusts

O AD não é o único lugar onde uma floresta confia em outra. Qualquer sistema **compartilhado** cria uma relação de confiança, mesmo sem aparecer na lista de trusts:

| O que é compartilhado | Por que é uma relação de confiança |
|---|---|
| **A mesma PKI** | Uma floresta aceita certificados emitidos pela CA da outra (capítulo [8](certificados.md)) |
| **Servidores de banco de dados ligados** | Um servidor executa consultas no outro com uma identidade fixa (capítulo [17](../o-metodo-do-atacante/atravessando-fronteiras.md)) |
| **Uma ACL com um SID externo** | Acesso direto, sem grupo nem FSP |
| **Sincronização com a nuvem** | O servidor de sincronização tem credenciais poderosas dos dois lados (capítulo [10](identidade-hibrida.md)) |

### Na prática: procurar infraestrutura compartilhada

Cada linha da tabela tem a sua consulta, e todas rodam com um usuário comum. Para a PKI, é a listagem dos `Enrollment Services` do capítulo [8](certificados.md), com `-Server` apontando para a outra floresta. Para as ACLs, é o bloco anterior deste capítulo. Para a nuvem, a busca pela conta `MSOL_`, no capítulo [10](identidade-hibrida.md). Para os bancos de dados, usa-se o **PowerUpSQL**, um módulo PowerShell que descobre e audita servidores SQL Server:

```powershell
# instâncias SQL do domínio e o nível de acesso que a sua conta tem em cada uma
Get-SQLInstanceDomain | Get-SQLServerInfo
# links que saem de uma instância para outros servidores
Get-SQLServerLink -Instance srv-sql.br.acme.local
```

Um link que termina em um servidor de outra floresta é uma travessia que não aparece em `Get-ADTrust`. Como segui-lo está no capítulo [17](../o-metodo-do-atacante/atravessando-fronteiras.md).

## Resumo do capítulo

Diante de qualquer trust, faça estas perguntas, nesta ordem:

| # | Pergunta | Se a resposta for sim |
|---|---|---|
| 1 | É **dentro** da floresta? | Não há filtragem: administrar um domínio é administrar a floresta |
| 2 | É **entre** florestas, com **SID History habilitado**? | Grupos com RID ≥ 1000 da outra floresta podem ser reivindicados |
| 3 | Há contas da minha floresta em **grupos** de lá? | FSPs: aquela conta é a chave |
| 4 | Há contas da minha floresta em **ACLs** de lá? | Acesso direto, invisível na lista de FSPs |
| 5 | É uma floresta **administrativa**? | Shadow Principals: quem está neles manda na produção |
| 6 | Há **infraestrutura compartilhada**? | PKI, bancos ligados, sincronização |
| 7 | Nenhuma das anteriores? | Ainda se atravessa como usuário comum, e vê-se o que foi compartilhado |
