# 2. Group Policy

## O problema que ela resolve

Uma empresa tem milhares de máquinas e precisa configurá-las de forma igual: quem é administrador local, que programas podem rodar, qual script executa na inicialização. Fazer isso máquina a máquina é inviável. A **Group Policy** permite definir a configuração uma vez no AD e deixar que cada computador a busque e aplique sozinho.

## Do que uma GPO é feita

Uma GPO (**Group Policy Object**) tem duas metades, guardadas em lugares diferentes:

<figure><img src="../../.gitbook/assets/ad-fig-08.svg" alt="As duas metades de uma GPO, identificadas pelo mesmo GUID"><figcaption><p>As duas metades de uma GPO, identificadas pelo mesmo GUID</p></figcaption></figure>

Consequência: **editar uma GPO exige escrever nos dois lugares**, no diretório (LDAP) e no SYSVOL (compartilhamento de arquivos). Quem ataca uma GPO precisa de acesso aos dois serviços.

## Onde uma GPO é ligada

Criar uma GPO não faz nada. Ela só vale quando é **ligada** a um contêiner. O vínculo fica no atributo `gPLink` do contêiner:

{% code title="O atributo gPLink de uma OU" %}
```
distinguishedName : OU=Servidores,DC=br,DC=acme,DC=local
gPLink            : [LDAP://cn={6AC1786C-016F-11D2-945F-00C04FB984F9},cn=policies,cn=system,DC=br,DC=acme,DC=local;0]
                            └── o GUID da GPO ligada aqui
```
{% endcode %}

Uma GPO pode ser ligada a três tipos de contêiner:

<figure><img src="../../.gitbook/assets/ad-fig-09.svg" alt="Ordem de aplicação. A que é aplicada por último vence em caso de conflito"><figcaption><p>Ordem de aplicação. A que é aplicada por último vence em caso de conflito</p></figcaption></figure>

O nível **Site** é o menos conhecido e o mais esquecido. Um **Site** representa uma localização física: um conjunto de sub-redes e os DCs que as atendem. Uma GPO ligada a um Site se aplica a **todos os computadores cujo IP cai nas sub-redes daquele Site, inclusive Domain Controllers**. Como os Sites ficam na partição Configuration, quase ninguém audita o que está ligado a eles.

### Na prática: listar GPOs e descobrir onde estão ligadas

O PowerView (o script de enumeração do capítulo [1](o-diretorio.md)) lista as GPOs e lê o `gPLink` das OUs. Para Sites, que moram na partição Configuration, o módulo ActiveDirectory da Microsoft tem cmdlets próprios. Tudo aqui é leitura comum do diretório, ao alcance de qualquer usuário.

```powershell
# todas as GPOs do domínio
Get-DomainGPO
# o que está ligado a uma OU: ler o gPLink e buscar a GPO pelo GUID que aparece nele
(Get-DomainOU -Identity Servidores).gplink
Get-DomainGPO -Identity '{6AC1786C-016F-11D2-945F-00C04FB984F9}'
# o Site e o que está ligado a ele
Get-ADReplicationSite -Server br.acme.local -Properties gpLink
# as sub-redes do Site, e as máquinas cujo IP cai em uma delas
Get-ADReplicationSubnet -Server br.acme.local -Filter *
Get-ADComputer -Filter * -Properties IPv4Address | Where-Object {$_.IPv4Address -like "10.20.30.*"} | Select Name, IPv4Address
```

Em cada GPO, `displayname` é o nome amigável, `name` é o GUID e `gpcfilesyspath` aponta para a metade que fica no SYSVOL. Se entre as máquinas do Site houver um Domain Controller, a GPO ligada ali chega a ele.

## Quem recebe a GPO

Estar no contêiner não é a única condição. Há dois filtros:

- **Filtro de segurança:** a GPO tem permissões; só quem tem *Apply Group Policy* a recebe. O padrão é "Authenticated Users".
- **Filtro WMI:** uma consulta avaliada **em cada computador**. A GPO só se aplica se a consulta retornar algum resultado.

{% code title="Um filtro WMI típico (linguagem WQL)" %}
```
SELECT * FROM Win32_OperatingSystem WHERE Version LIKE "10.%" AND ProductType = "3"
  → a GPO só se aplica em servidores Windows 10/2016 ou mais novos
```
{% endcode %}

O detalhe que vira ataque: o filtro WMI é **um objeto separado no AD**, em `CN=SOM,CN=WmiPolicy,CN=System`, **com permissões próprias**. Alguém pode não ter direito nenhum sobre a GPO e ainda assim poder editar o filtro que decide onde ela vale.

### Na prática: achar filtros WMI e as GPOs que dependem deles

O PowerView não tem função pronta para filtros WMI, então a consulta vai direto aos objetos: primeiro as GPOs cujo `gPCWQLFilter` não está vazio, depois os filtros em si, e por fim a lista de permissões de cada filtro (capítulo [3](permissoes.md)).

```powershell
# GPOs que têm um filtro WMI associado
(Get-DomainObject -SearchBase "CN=Policies,CN=System,DC=br,DC=acme,DC=local" -LDAPFilter "(objectclass=groupPolicyContainer)" | ?{$_.gpcwqlfilter -ne $null}).Displayname
# o conteúdo de cada filtro: nome e consulta WQL
Get-DomainObject -SearchBase "CN=SOM,CN=WmiPolicy,CN=System,DC=br,DC=acme,DC=local" -LDAPFilter "(objectclass=msWMI-Som)" -Properties name,mswmi-name,mswmi-parm2 | fl
# quem pode escrever no filtro
Get-DomainObjectAcl -SearchBase "CN=SOM,CN=WmiPolicy,CN=System,DC=br,DC=acme,DC=local" -LDAPFilter "(objectclass=msWMI-Som)" -ResolveGUIDs | ?{$_.ActiveDirectoryRights -like "*WriteProperty*"} | %{ConvertFrom-SID $_.SecurityIdentifier}
```

A consulta WQL fica no atributo `msWMI-Parm2` do filtro. Quem aparecer na última resposta decide onde a GPO vale; o que fazer com isso está no capítulo [16](../o-metodo-do-atacante/de-uma-permissao-a-um-acesso.md).

## Quando a GPO é aplicada

O computador não recebe a política na hora. Ele a busca periodicamente:

| Quem | Intervalo padrão |
|---|---|
| Estações e servidores membros | A cada 90 minutos, com variação aleatória de até 30 |
| Domain Controllers | A cada 5 minutos |
| Sob demanda | `gpupdate /force` na máquina |

Uma alteração maliciosa em GPO, portanto, não tem efeito imediato: espera-se o próximo ciclo.

## O que uma GPO consegue fazer

| Configuração | Efeito | Uso em ataque |
|---|---|---|
| **Restricted Groups / Local Users and Groups** | Define os membros de grupos **locais** das máquinas | Tornar um grupo do domínio administrador local |
| **Tarefas agendadas** (inclusive "imediatas") | Executa um comando, normalmente como SYSTEM | Execução de código em todas as máquinas alvo |
| **Scripts** de inicialização e de logon | Executa na inicialização (SYSTEM) ou no logon (usuário) | Idem |
| **Registro** e configurações de segurança | Altera chaves, direitos de usuário, auditoria | Enfraquecer defesas |
| **Instalação de software** | Instala pacotes MSI | Idem |

{% code title="O que 'Restricted Groups' significa na prática" %}
```
GPO "Admins locais de servidores", ligada à OU Servidores

    Grupo local Administrators  ←  membro: BR\AdminsServidores

Efeito: em TODA máquina da OU Servidores, quem estiver no grupo de domínio
AdminsServidores é administrador local, sem que nada esteja configurado na máquina.
```
{% endcode %}

Isso responde a uma pergunta frequente: "por que este grupo é administrador daquela máquina, se nada na máquina diz isso?". Quase sempre a resposta está em uma GPO.

### Na prática: ver os grupos que uma GPO torna administradores locais

`Get-DomainGPOLocalGroup`, do PowerView, lê as políticas e devolve os grupos de domínio que alguma GPO coloca em grupos locais das máquinas. O passo seguinte é ver quem está nesse grupo.

```powershell
Get-DomainGPOLocalGroup
Get-DomainGroupMember -Identity AdminsServidores
```

{% code title="Get-DomainGPOLocalGroup (campos selecionados)" %}
```
GPODisplayName : Admins locais de servidores
GPOName        : {6AC1786C-016F-11D2-945F-00C04FB984F9}
GroupName      : BR\AdminsServidores
GroupMemberOf  : {S-1-5-32-544}              ← o SID do grupo local Administrators
```
{% endcode %}

Falta saber **em que máquinas** isso vale: são as do contêiner onde a GPO está ligada, que o bloco sobre `gPLink` ensina a achar. Um grupo sem membros aqui não é um beco sem saída. Quem puder colocar alguém nele (capítulo [3](permissoes.md)) vira administrador dessas máquinas.

## Por que GPO é poder

<figure><img src="../../.gitbook/assets/ad-fig-10.svg" alt="Controlar qualquer elo desta cadeia é controlar as máquinas no fim dela"><figcaption><p>Controlar qualquer elo desta cadeia é controlar as máquinas no fim dela</p></figcaption></figure>

Há mais de uma forma de abusar da mesma cadeia:

- **Editar a GPO:** acrescentar uma tarefa agendada ou um administrador local.
- **Editar o filtro WMI:** fazer uma GPO existente passar a se aplicar onde antes não se aplicava.
- **Mover um objeto** para dentro de um contêiner onde uma GPO conveniente já se aplica.
- **Ligar** uma GPO a um contêiner, se você puder escrever no `gPLink` dele.

{% hint style="warning" %}
**Erro comum**

"Para comprometer um servidor por GPO eu preciso de permissão no servidor." Não. Você precisa de permissão **na GPO** (ou no filtro, ou no contêiner). O servidor aplica a política por conta própria, com privilégio de SYSTEM.
{% endhint %}

### Na prática: descobrir quem pode editar uma GPO

A metade da GPO que fica no diretório é um objeto como outro qualquer, com lista de permissões própria. A função `Find-InterestingDomainAcl`, do PowerView, aceita o DN da GPO como base da busca e mostra quem tem direito de modificá-la.

```powershell
Find-InterestingDomainAcl -SearchBase "CN={GUID da GPO},CN=Policies,CN=System,DC=br,DC=acme,DC=local" -ResolveGUIDs | ?{$_.IdentityReferenceName -match 'bruno'}
```

Sem o filtro final, a resposta traz todas as contas fora do padrão que têm algum direito de modificação sobre a política. Como ler essa saída é assunto do capítulo [3](permissoes.md); os comandos que usam cada elo da cadeia estão no capítulo [16](../o-metodo-do-atacante/de-uma-permissao-a-um-acesso.md).

## Resumo do capítulo

{% hint style="success" %}
**Em uma frase**

Uma GPO é configuração que as máquinas buscam e aplicam sozinhas como SYSTEM. Quem controla a GPO, o filtro WMI dela ou o contêiner onde ela é ligada controla as máquinas.
{% endhint %}
