# 1. O diretório: objetos, domínios e florestas

## O que o Active Directory é

O Active Directory (AD) é duas coisas ao mesmo tempo:

1. Um **banco de dados** de tudo o que existe na rede da empresa: pessoas, computadores, grupos, políticas, relações de confiança.
2. Um conjunto de **serviços** que usam esse banco: autenticar usuários, responder a consultas, aplicar políticas.

Os servidores que guardam o banco e oferecem os serviços são os **Domain Controllers (DCs)**.

<figure><img src="../../.gitbook/assets/ad-fig-01.svg" alt="O que roda dentro de um Domain Controller"><figcaption><p>O que roda dentro de um Domain Controller</p></figcaption></figure>

Guarde esta figura. Quase todo ataque da apostila conversa com um destes serviços:

- pedir tickets ao **KDC**;
- ler ou escrever objetos por **LDAP** ou **ADWS**;
- pedir segredos pelo protocolo de **replicação**;
- ler ou alterar arquivos no **SYSVOL**.

{% hint style="info" %}
**Analogia**

Pense no AD como o cartório e a portaria de um condomínio fechado, no mesmo prédio. O cartório guarda o cadastro de todos os moradores e as chaves de todas as portas. A portaria confere quem você é e entrega um crachá. Quem controla esse prédio controla o condomínio.
{% endhint %}

## Objetos e atributos

Tudo no AD é um **objeto**, e todo objeto é um conjunto de **atributos** (pares nome e valor). Uma usuária é um objeto; o computador dela também; um grupo também.

{% code title="Objeto de usuário (atributos selecionados)" %}
```
distinguishedName    : CN=ana,OU=Vendas,DC=br,DC=acme,DC=local   ← o "endereço" do objeto na árvore
objectClass          : user                                      ← o tipo, que define quais atributos existem
sAMAccountName       : ana                                       ← o nome de logon
userPrincipalName    : ana@br.acme.local
objectSid            : S-1-5-21-1111111111-2222222222-3333333333-1105   ← a identidade de verdade
memberOf             : CN=Vendas,OU=Grupos,DC=br,DC=acme,DC=local
userAccountControl   : NORMAL_ACCOUNT                            ← flags: desabilitada, sem pré-auth, delegação...
servicePrincipalName :                                           ← vazio em usuários comuns
pwdLastSet           : 12/03/2026 09:14:02
nTSecurityDescriptor : (dono + lista de permissões)               ← quem pode fazer o quê COM ESTE objeto
unicodePwd           : (hash da senha, nunca devolvido por LDAP) ← só sai pela replicação
```
{% endcode %}

Três ideias saem daqui e voltam em todo o resto da apostila:

- **A identidade é o SID, não o nome.** Nomes existem para as pessoas; o sistema decide tudo por SID.
- **Cada objeto carrega a própria lista de permissões** (`nTSecurityDescriptor`). Não existe uma tabela central de "quem é admin de quê". Para saber quem controla um objeto, lê-se o descritor *daquele* objeto.
- **Um ataque de AD costuma ser a alteração de um atributo.** Quando você ler "RBCD", "Shadow Credentials" ou "BadSuccessor", repare que todos se resumem a: *alguém conseguiu escrever no atributo X do objeto Y*.

O conjunto de tipos de objeto e de atributos possíveis é o **schema**. Recursos novos (LAPS, contas gerenciadas) chegam ao AD como novos atributos e classes no schema, e é por isso que cada recurso novo traz atributos novos para aprender.

{% code title="Como ler um Distinguished Name (da direita para a esquerda)" %}
```
CN=ana , OU=Vendas , DC=br , DC=acme , DC=local
  │          │        └────────┬─────────┘
  │          │                 └── o domínio: br.acme.local
  │          └── a Unidade Organizacional (pasta) onde o objeto está
  └── o nome do objeto

CN = Common Name     OU = Organizational Unit     DC = Domain Component
```
{% endcode %}

### Na prática: listar usuários e ler seus atributos

Duas ferramentas leem esses objetos, e elas voltam em quase todos os capítulos. O **módulo ActiveDirectory** é o conjunto oficial de cmdlets da Microsoft: é assinado, funciona mesmo com o PowerShell em modo restrito (capítulo [11](../as-defesas/o-que-as-defesas-enxergam.md)) e conversa com o ADWS, o que faz dele a opção mais discreta. O **PowerView** é um script PowerShell de enumeração feito para quem ataca: responde de forma mais direta às perguntas ofensivas, mas consulta por LDAP e é bem conhecido das defesas. Como carregar cada um está no capítulo [13](../o-metodo-do-atacante/ciclo-de-ataque-e-enumeracao.md).

```powershell
# módulo ActiveDirectory
Get-ADUser -Filter * -Properties * | select SamAccountName,Description
Get-ADUser -Identity ana -Properties *
# PowerView
Get-DomainUser | select samaccountname,description
Get-DomainUser -Identity ana
```

O módulo oficial devolve só os atributos básicos se você não pedir os demais com `-Properties`; o PowerView devolve todos. O campo de descrição merece uma passada de olhos: é texto livre, e às vezes guarda o que não devia.

## Domínio, árvore e floresta

<figure><img src="../../.gitbook/assets/ad-fig-02.svg" alt="Floresta, árvore e domínios. A linha azul é a fronteira de segurança"><figcaption><p>Floresta, árvore e domínios. A linha azul é a fronteira de segurança</p></figcaption></figure>

| Termo | O que é | Para que serve |
|---|---|---|
| **Domínio** | Um conjunto de objetos com administração, DCs e conta `krbtgt` próprios | Unidade de **administração** e de **replicação** |
| **Árvore** | Domínios com nomes contíguos (pai e filhos) | Organização de nomes |
| **Floresta** | Todos os domínios que compartilham schema e configuração. O primeiro domínio criado é a **raiz** | A **fronteira de segurança** |
| **Domain Admins** | Grupo que administra um domínio | |
| **Enterprise Admins** | Grupo que só existe na raiz e administra a floresta inteira | |

{% hint style="warning" %}
**Erro comum**

"Cada domínio é isolado dos outros." Não é. Domínios da mesma floresta confiam uns nos outros por construção, e quem administra um deles consegue chegar a Enterprise Admin (capítulo [17](../o-metodo-do-atacante/atravessando-fronteiras.md)). **O que isola é a floresta.** É por isso que empresas que precisam de separação real criam florestas distintas.
{% endhint %}

### Na prática: identificar o domínio e seus DCs

Com o módulo ActiveDirectory, duas consultas dizem onde você está: uma descreve o domínio, a outra devolve um Domain Controller dele, com nome e endereço. O parâmetro `-Server` dirige a mesma pergunta a outro domínio, e é assim que se olha a raiz a partir do filho.

```powershell
Get-ADDomain -Identity br.acme.local
Get-ADDomainController -Server br.acme.local
Get-ADDomainController -Server acme.local
```

{% code title="Get-ADDomain (campos selecionados)" %}
```
DNSRoot      : br.acme.local
Forest       : acme.local
ParentDomain : acme.local
DomainSID    : S-1-5-21-1111111111-2222222222-3333333333
PDCEmulator  : DC-BR01.br.acme.local
```
{% endcode %}

`Forest` e `ParentDomain` mostram que existe algo acima deste domínio. `DomainSID` é o prefixo de todos os SIDs criados nele, assunto de uma seção adiante.

## Domain Controllers e replicação

Um domínio costuma ter vários DCs. Todos aceitam alterações, e as mudanças são copiadas entre eles pelo protocolo de **replicação** (DRS). Esse protocolo existe para que um DC possa pedir a outro: "me mande tudo o que mudou, inclusive os segredos das contas".

<figure><img src="../../.gitbook/assets/ad-fig-03.svg" alt="A replicação é legítima entre DCs. O DCSync é alguém que não é DC fazendo o mesmo pedido"><figcaption><p>A replicação é legítima entre DCs. O DCSync é alguém que não é DC fazendo o mesmo pedido</p></figcaption></figure>

Essa é a origem do **DCSync**: o direito de replicar não é exclusivo de DCs. É uma permissão comum sobre o objeto do domínio, que pode ser dada a qualquer conta. Quem a tem pede os segredos de quem quiser, de longe, sem tocar no DC.

## As partições do diretório

O banco é dividido em partições, e cada uma replica para um conjunto diferente de DCs. Saber o que mora em cada uma explica por que certos ataques cruzam domínios.

<figure><img src="../../.gitbook/assets/ad-fig-04.svg" alt="As três partições e até onde cada uma replica"><figcaption><p>As três partições e até onde cada uma replica</p></figcaption></figure>

A consequência prática: **o que está na partição Configuration vale para a floresta inteira**. Um template de certificado mal configurado não é um problema "do domínio raiz"; é de todos os domínios. O mesmo vale para Sites.

Há ainda o **Global Catalog (GC)**: uma cópia parcial, somente leitura, dos objetos de *todos* os domínios da floresta, mantida em alguns DCs para acelerar buscas.

## SIDs: a identidade de verdade

{% code title="Anatomia de um SID" %}
```
S-1-5-21-1111111111-2222222222-3333333333-1105
└──┬───┘ └──────────────┬──────────────┘ └┬─┘
   │                    │                 └── RID: identifica o objeto DENTRO do domínio
   │                    └── identificador do domínio (único por domínio)
   └── prefixo fixo de contas de domínio

SID do domínio = S-1-5-21-1111111111-2222222222-3333333333
SID do objeto  = SID do domínio + "-" + RID
```
{% endcode %}

Alguns RIDs são iguais em todo domínio. Reconhecê-los de vista economiza tempo:

| RID / SID | Quem é |
|---|---|
| `-500` | Administrator embutido do domínio |
| `-502` | Conta `krbtgt` |
| `-512` | Domain Admins |
| `-513` | Domain Users |
| `-516` | Domain Controllers |
| `-519` | Enterprise Admins (só na raiz) |
| `S-1-5-9` | Enterprise Domain Controllers |
| `≥ 1000` | Tudo o que a organização criou: usuários, grupos e computadores comuns |

A divisão entre RIDs abaixo e acima de 1000 parece detalhe, mas decide o que atravessa uma fronteira de floresta (capítulo [9](trusts.md)).

### Na prática: obter SIDs e traduzi-los em nomes

As ferramentas de ataque pedem SIDs o tempo todo (o do domínio, o de um grupo, o de uma conta), e as listagens de permissões os devolvem crus. Vale saber ir nos dois sentidos, com as mesmas duas ferramentas.

```powershell
# o SID de um domínio (módulo ActiveDirectory)
Get-ADDomain -Identity acme.local | select DomainSID
# o SID de um objeto (PowerView)
Get-DomainUser -Identity ana | select name,objectsid
# o caminho de volta: de um SID para o nome (PowerView)
Convert-SidToName S-1-5-21-1111111111-2222222222-3333333333-1105
```

Para chegar ao SID de um grupo conhecido, junte o SID do domínio ao RID da tabela: Enterprise Admins é o SID de `acme.local` seguido de `-519`.

## Do logon ao acesso: o token

Como o sistema usa os SIDs para decidir um acesso:

<figure><img src="../../.gitbook/assets/ad-fig-05.svg" alt="Uma decisão de acesso é uma comparação de listas de SIDs"><figcaption><p>Uma decisão de acesso é uma comparação de listas de SIDs</p></figcaption></figure>

Guarde o **token**: é a lista de SIDs que acompanha tudo o que você executa. Se um ataque consegue colocar um SID a mais nessa lista (o de Domain Admins, por exemplo), o sistema passa a tratá-lo como membro do grupo. É exatamente o que tickets forjados fazem.

### Na prática: ver o que está no seu token

O `whoami` é do próprio Windows. Com `/groups`, ele lista cada grupo do token atual ao lado do SID correspondente.

```powershell
whoami /groups
```

O token é montado no logon: um grupo em que você acabou de entrar só aparece depois de um logon novo. Em máquinas monitoradas, até o `whoami` pode gerar alerta; `set username` responde "quem sou eu" sem executar binário nenhum.

## Grupos e seus escopos

Grupos servem para dar permissões a muitos de uma vez. Grupos podem conter grupos, e os direitos se acumulam ao longo da cadeia.

<figure><img src="../../.gitbook/assets/ad-fig-06.svg" alt="Associação aninhada. Ana herda o direito do grupo mais externo"><figcaption><p>Associação aninhada. Ana herda o direito do grupo mais externo</p></figcaption></figure>

Na figura, Ana não tem nenhum direito direto. Mas o grupo dela é membro de outro, que tem controle total sobre um terceiro. Olhar só os direitos da usuária não revela nada. **Sempre resolva a associação de forma recursiva.**

O **escopo** do grupo define de onde podem vir os membros:

| Escopo | Membros podem vir de | Recebe permissão em |
|---|---|---|
| **Domain Local** (inclui os embutidos, como `Administrators`) | Qualquer domínio da floresta **e de florestas confiáveis** | Só no próprio domínio |
| **Global** (ex.: Domain Admins) | Só do próprio domínio | Qualquer domínio |
| **Universal** (ex.: Enterprise Admins) | Qualquer domínio da floresta | Qualquer domínio da floresta |

Só grupos **Domain Local** aceitam membros de outra floresta. Então é neles que um administrador coloca alguém de fora quando quer dar acesso. Isso reaparece no capítulo [9](trusts.md), com os Foreign Security Principals.

### Na prática: listar grupos, membros e associação recursiva

As duas ferramentas listam os membros de um grupo. O caminho contrário (em que grupos uma conta está) é o que revela direitos indiretos, e aqui há uma armadilha: o cmdlet oficial `Get-ADPrincipalGroupMembership` devolve só os grupos **diretos**.

```powershell
# detalhes e membros de um grupo: módulo ActiveDirectory e PowerView
Get-ADGroup -Identity AdminsServidores -Properties Description
Get-ADGroupMember -Identity "Domain Admins"
Get-DomainGroupMember -Identity "Domain Admins"
# Enterprise Admins só existe na raiz: a pergunta vai para lá
Get-ADGroupMember -Identity "Enterprise Admins" -Server acme.local
# os grupos diretos de uma conta
Get-ADPrincipalGroupMembership -Identity ana
```

Para subir a cadeia inteira, basta uma função curta que chama a si mesma para cada grupo encontrado. Ela usa o módulo ActiveDirectory, que precisa estar carregado:

```powershell
# cole a função na sessão...
function Get-ADPrincipalGroupMembershipRecursive ($SamAccountName)
{
    $groups = @(Get-ADPrincipalGroupMembership -Identity $SamAccountName -ResourceContextServer br.acme.local | select -ExpandProperty distinguishedname)
    $groups
    if ($groups.count -gt 0)
    {
        foreach ($group in $groups)
        {
            Get-ADPrincipalGroupMembershipRecursive $group
        }
    }
}
# ...e chame-a com o nome da conta
Get-ADPrincipalGroupMembershipRecursive 'ana'
```

Para a Ana da figura, a consulta direta mostra `Vendas`; a função mostra também `Gerentes`. É sobre esse segundo grupo que a busca por permissões do capítulo [3](permissoes.md) dá resultado.

## Computadores também são contas

Cada computador do domínio tem um objeto próprio e é um **principal de segurança**, como um usuário:

- o nome de conta termina em `$` (ex.: `SRV-WEB$`);
- tem **senha** (aleatória, longa, trocada automaticamente a cada 30 dias) e, portanto, chaves Kerberos;
- autentica-se no domínio, recebe tickets e pode ter permissões;
- os serviços do sistema que rodam como `SYSTEM` usam a identidade **da máquina** na rede.

{% hint style="success" %}
**Em uma frase**

Quem é administrador local (ou SYSTEM) de uma máquina consegue agir na rede **como a conta daquela máquina**. Várias técnicas dependem disso, em especial a delegação (capítulo [6](delegacao-kerberos.md)).
{% endhint %}

### Na prática: listar computadores

A lista de computadores é o mapa de alvos do domínio: cada linha é uma máquina onde alguém é administrador e uma conta com chaves próprias. Listar só consulta o DC; nenhuma das máquinas é tocada.

```powershell
# módulo ActiveDirectory
Get-ADComputer -Filter * -Properties IPv4Address | select Name,IPv4Address
# PowerView
Get-DomainComputer | select name
Get-DomainComputer -Identity srv-web
```

A consulta a um computador só (a última linha) traz o objeto inteiro: sistema operacional, SPNs registrados e os atributos de delegação que o capítulo [6](delegacao-kerberos.md) ensina a ler.

## Unidades Organizacionais

Uma **OU** é uma pasta dentro do domínio. Tem dois usos, e os dois interessam a um atacante:

<figure><img src="../../.gitbook/assets/ad-fig-07.svg" alt="Uma OU serve para delegar administração e para aplicar políticas"><figcaption><p>Uma OU serve para delegar administração e para aplicar políticas</p></figcaption></figure>

- **Delegar administração:** permissões colocadas na OU são **herdadas** pelos objetos dentro dela.
- **Aplicar políticas:** GPOs ligadas à OU valem para os usuários e computadores que estão nela.

Por isso, **o lugar onde um objeto está na árvore faz parte da segurança dele**. Mover um objeto de uma OU para outra troca as permissões que ele herda e as políticas que recebe.

### Na prática: listar OUs e o que há dentro de cada uma

O PowerView lista as OUs e, a partir do DN de uma delas, os objetos que ela contém. O módulo ActiveDirectory faz a segunda parte com `Get-ADObject`, apontando a busca para o DN da OU.

```powershell
# PowerView: todas as OUs, depois os objetos de uma delas
Get-DomainOU
(Get-DomainOU -Identity Servidores).distinguishedname | %{Get-DomainObject -SearchBase $_} | select name,samaccounttype
# módulo ActiveDirectory: o conteúdo de uma OU
Get-ADObject -Filter * -SearchBase 'OU=Servidores,DC=br,DC=acme,DC=local' | Select Name,ObjectClass
```

Na saída do `Get-DomainOU`, repare no atributo `gplink` de cada OU: ele diz que políticas estão ligadas ali, assunto do próximo capítulo.

## Resumo do capítulo

{% hint style="success" %}
**Em uma frase**

O AD é um banco de objetos com atributos, replicado entre DCs. A identidade é o SID, as permissões ficam em cada objeto, e a floresta (não o domínio) é a fronteira de segurança.
{% endhint %}
