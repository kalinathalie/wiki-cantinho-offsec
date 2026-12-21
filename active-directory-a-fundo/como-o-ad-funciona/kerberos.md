# 5. Kerberos

## A ideia central

O Kerberos resolve um problema: como provar a identidade a dezenas de serviços sem enviar a senha a nenhum deles, e sem que cada serviço precise perguntar ao DC a cada acesso?

A resposta são **tickets**: provas com prazo de validade, emitidas por uma autoridade em quem todos confiam (o **KDC**, um serviço que roda em todo Domain Controller).

{% hint style="info" %}
**Analogia**

Um parque de diversões. Na bilheteria você mostra o documento **uma vez** e recebe uma **pulseira** (o TGT). Com a pulseira, você vai a um guichê e pega um **bilhete para um brinquedo específico** (o service ticket). O operador do brinquedo não liga para a bilheteria: ele só confere se o bilhete é autêntico. Quem souber falsificar a pulseira entra em tudo; quem souber falsificar o bilhete de um brinquedo entra naquele brinquedo.
{% endhint %}

## Três chaves, três segredos

Todo o protocolo se apoia em quem conhece qual chave:

<figure><img src="../../.gitbook/assets/ad-fig-23.svg" alt="As três chaves do Kerberos. Cada ticket é cifrado com a chave de quem vai LER o ticket"><figcaption><p>As três chaves do Kerberos. Cada ticket é cifrado com a chave de quem vai LER o ticket</p></figcaption></figure>

A regra que explica tudo: **um ticket é cifrado com a chave de quem vai recebê-lo**. O TGT é para o KDC ler de volta, então é cifrado com a chave do `krbtgt`. O service ticket é para o serviço ler, então é cifrado com a chave do serviço. O cliente carrega os tickets, mas **não consegue abri-los**.

## O fluxo completo

<figure><img src="../../.gitbook/assets/ad-fig-24.svg" alt="O fluxo Kerberos. Os passos 1 e 2 acontecem uma vez; 3 a 5 se repetem para cada serviço"><figcaption><p>O fluxo Kerberos. Os passos 1 e 2 acontecem uma vez; 3 a 5 se repetem para cada serviço</p></figcaption></figure>

| Passo | Nome | O que prova | O que o atacante tira daqui |
|---|---|---|---|
| 1 | AS-REQ | "Eu conheço a chave da ana" | Quem tem a chave de uma conta pede um TGT como ela |
| 2 | AS-REP | O KDC devolve o **TGT** | |
| 3 | TGS-REQ | "Eu tenho um TGT válido" | Quem tem um TGT pede tickets para qualquer serviço |
| 4 | TGS-REP | O KDC devolve o **service ticket** | |
| 5 | AP-REQ | "O KDC me deu este ticket para você" | O serviço **acredita no conteúdo** do ticket |

Uma observação de vocabulário: **service ticket**, **ST** e "**TGS**" são usados como sinônimos. A rigor, TGS é o nome do serviço que emite, mas ferramentas e materiais chamam o próprio ticket de TGS.

### Na prática: percorrer o fluxo com o Rubeus

O **Rubeus**, binário .NET que fala Kerberos direto com o KDC, tem um verbo para cada metade do fluxo: `asktgt` faz os passos 1 e 2, `asktgs` faz os passos 3 e 4. A chave AES256 da conta vem do verbo `hash` (capítulo [4](credenciais-e-sessoes-de-logon.md)) ou de uma extração (capítulo [15](../o-metodo-do-atacante/extracao-de-credenciais.md)).

```powershell
# passos 1 e 2: pedir um TGT e injetar na sessão atual (não exige privilégio)
Rubeus.exe asktgt /user:ana /aes256:<chave aes256> /ptt
# ou gravar o TGT em arquivo, para usar depois
Rubeus.exe asktgt /user:ana /domain:br.acme.local /aes256:<chave aes256> /opsec /outfile:ana.tgt
# passos 3 e 4: apresentar o TGT e pedir um service ticket
Rubeus.exe asktgs /service:cifs/srv-files.br.acme.local /ticket:ana.tgt /ptt
# passo 5: ao acessar o serviço, o Windows apresenta o ticket sozinho
dir \\srv-files.br.acme.local\<compartilhamento>
```

As opções se repetem em toda a apostila: `/ptt` injeta o ticket obtido na sessão atual, `/outfile:` grava em arquivo e `/nowrap` imprime o ticket em base64 em uma linha só, para copiar. Em `asktgs`, `/ticket:` aceita o arquivo ou o base64 do TGT, e `/dc:` escolhe a que DC enviar o pedido, o que se torna necessário entre domínios.

Um cuidado: injetar um TGT na sessão atual **substitui** o TGT que estava nela. Para não perder a identidade original, a prática é injetar em um processo à parte, criado com `/createnetonly` (capítulo [4](credenciais-e-sessoes-de-logon.md)).

## O que há dentro de um ticket

{% code title="Estrutura de um ticket (TGT ou service ticket)" %}
```
PARTE EM CLARO  (qualquer um lê)
    realm       : BR.ACME.LOCAL
    sname       : cifs/srv-files.br.acme.local      ← para qual serviço é o ticket

PARTE CIFRADA  (com a chave do serviço; no TGT, com a chave do krbtgt)
    cliente     : ana@BR.ACME.LOCAL
    validade    : início, fim, renovável até
    chave de sessão
    PAC         : SIDs do usuário e dos grupos      ← a identidade
```
{% endcode %}

Dois detalhes importam muito:

- **O nome do serviço (`sname`) fica na parte em claro.** Ele não é protegido pela cifra. Se duas classes de serviço rodam sob a **mesma conta**, um ticket emitido para uma pode ter o nome trocado para a outra e continua abrindo, porque a chave é a mesma.
- **O PAC fica na parte cifrada.** Só quem tem a chave consegue ler ou alterar a identidade.

## O PAC

O **PAC** (*Privilege Attribute Certificate*) é onde o ticket carrega **quem você é**:

{% code title="O conteúdo de um PAC" %}
```
Usuário        : ana                      RID 1105
Grupo primário : Domain Users             RID 513
Grupos         : 513 (Domain Users), 1120 (Vendas), 1133 (Gerentes)
SIDs extras    : S-1-5-21-...-519         ← é AQUI que entra o SID History
Assinaturas    : com a chave do krbtgt e com a chave do serviço
```
{% endcode %}

O serviço de destino monta o token de acesso **a partir do PAC**, sem consultar o DC. Isso tem três consequências que você vai rever várias vezes:

1. **Mudou de grupo? Precisa de ticket novo.** O PAC é escrito quando o TGT é emitido. O ticket antigo não sabe da mudança.
2. **Quem consegue assinar um ticket escreve o PAC que quiser.** Um ticket forjado é um PAC forjado.
3. **O campo "SIDs extras" é a porta entre domínios.** Ele foi criado para migrações (SID History), e é nele que um atacante coloca o SID de um grupo privilegiado de outro domínio.

## O que o KDC confere, e o que não confere

{% code title="A lógica do KDC ao receber um TGS-REQ (simplificada)" %}
```
recebe: TGT + nome do serviço (SPN)

1. Consigo abrir este TGT com a chave do krbtgt?        # única prova de autenticidade
       não → recusa
2. O TGT está dentro da validade?
       não → recusa
3. Existe uma conta com este SPN registrado?
       não → erro "serviço desconhecido"
4. O usuário tem permissão de usar o serviço?           # NÃO É VERIFICADO
5. Copia o PAC do TGT para o novo ticket, cifra com a chave da conta do serviço e devolve.
```
{% endcode %}

O passo 4 não existe. **A autorização é feita pelo serviço, não pelo KDC.** Qualquer usuário autenticado consegue um ticket para qualquer serviço do domínio. Se terá acesso é outra história, decidida depois, pelo serviço, olhando o PAC.

E o passo 1 mostra a fragilidade central: a **única** coisa que torna um TGT autêntico é ter sido cifrado com a chave do `krbtgt`. Quem obtém essa chave produz TGTs que o KDC não distingue dos verdadeiros.

## SPN: o endereço de um serviço

Para emitir um service ticket, o KDC precisa saber **qual conta roda aquele serviço**, para usar a chave dela. Essa associação é o **SPN** (*Service Principal Name*), guardado no atributo `servicePrincipalName` da conta.

{% code title="Anatomia de um SPN" %}
```
cifs / srv-files.br.acme.local
 │           │
 │           └── o host onde o serviço roda
 └── a CLASSE do serviço

MSSQLSvc / srv-sql.br.acme.local : 1433        ← alguns incluem a porta
ldap / dc-br01.br.acme.local / br.acme.local   ← ou um nome adicional
```
{% endcode %}

| Classe | Serviço | O que um ticket para ela permite |
|---|---|---|
| `krbtgt` | O próprio KDC | É o TGT. `krbtgt/OUTRODOMINIO` é uma referência para outro domínio |
| `cifs` | Compartilhamento de arquivos (SMB) | Ler e gravar arquivos, incluindo `C$` |
| `http` | WinRM e PowerShell Remoting | Executar comandos remotamente |
| `host` | Vários serviços do sistema | Administração remota |
| `ldap` | O diretório | Consultar e **alterar** o AD; replicar (DCSync) |
| `MSSQLSvc` | SQL Server | Conectar ao banco |

As classes `cifs`, `http` e `host` de uma máquina são registradas todas na **conta de computador** dela. Lembre do detalhe do `sname` em claro: um ticket para `cifs/srv-files` pode ser reaproveitado como `http/srv-files`, porque as duas classes usam a mesma chave.

{% hint style="success" %}
**Em uma frase**

Um ticket **LDAP para um DC** é mais valioso do que parece: com ele se lê e se **altera** o diretório com a identidade que está no ticket.
{% endhint %}

### Na prática: ver os SPNs de uma conta

O SPN é um atributo comum, legível por qualquer usuário. O **PowerView**, script PowerShell de enumeração, devolve o objeto da conta; basta pedir o atributo `serviceprincipalname`.

```powershell
# os SPNs de uma conta de computador
Get-DomainComputer -Identity srv-files | select -ExpandProperty serviceprincipalname
# os SPNs de uma conta de serviço
Get-DomainUser -Identity svc-sql | select -ExpandProperty serviceprincipalname
```

A resposta diz que classes de serviço aquela conta atende, ou seja, para que serviços um ticket cifrado com a chave dela é aceito. Quando o SPN está em uma conta de **usuário**, a chave vem de uma senha escolhida por uma pessoa, e isso abre o ataque da seção sobre Kerberoasting.

## Como um ticket aparece para você

{% code title="Lendo a saída do klist" %}
```
#0>  Client: ana @ BR.ACME.LOCAL                     ← de quem é o ticket
     Server: krbtgt/BR.ACME.LOCAL @ BR.ACME.LOCAL    ← krbtgt/DOMINIO = é um TGT
     KerbTicket Encryption Type: AES-256-CTS-HMAC-SHA1-96
     Start Time: 5/3/2026 09:15:51
     End Time:   5/3/2026 19:15:51                   ← validade de 10 horas
     Renew Time: 12/3/2026 09:15:51

#1>  Client: ana @ BR.ACME.LOCAL
     Server: cifs/srv-files.br.acme.local @ BR.ACME.LOCAL   ← classe/host = service ticket
     KerbTicket Encryption Type: AES-256-CTS-HMAC-SHA1-96
```
{% endcode %}

A linha `Server` diz o que você tem: `krbtgt/...` é um TGT; qualquer outra coisa é um service ticket para aquele serviço.

Tickets circulam em dois formatos de arquivo: **`.kirbi`** (Windows, Rubeus) e **`.ccache`** (ferramentas Linux e Python). O conteúdo é o mesmo, e há conversores entre eles.

### Na prática: listar, injetar e limpar tickets

O `klist` é do próprio Windows e só enxerga a sua sessão de logon. O Rubeus entra quando é preciso olhar as sessões dos outros (o que exige administrador local) ou colocar na sua sessão um ticket que veio de fora.

```powershell
# os tickets da sua sessão
klist
# os tickets de todas as sessões da máquina, por LUID
Rubeus.exe triage
# injetar na sessão atual um ticket em arquivo .kirbi ou em base64
Rubeus.exe ptt /ticket:<arquivo.kirbi ou base64>
# converter um .ccache em .kirbi, o formato que o ptt aceita
minikerberos-ccache2kirbi.exe <arquivo.ccache> .
# esvaziar a sessão
klist purge
```

Depois de injetar, confira com `klist` se o ticket está lá e para qual serviço ele é. O `klist purge` serve para trocar de identidade sem misturar tickets, e também depois de entrar em um grupo: enquanto o ticket antigo existir, vale o PAC antigo. Extrair os tickets que o `triage` lista é assunto do capítulo [15](../o-metodo-do-atacante/extracao-de-credenciais.md).

## A matriz de falsificação

Juntando tudo, cada chave que um atacante obtém corresponde a um tipo de ticket que ele consegue fabricar:

<figure><img src="../../.gitbook/assets/ad-fig-25.svg" alt="O que cada chave permite forjar"><figcaption><p>O que cada chave permite forjar</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/ad-fig-26.svg" alt="Com a chave do krbtgt, o atacante produz o que normalmente só o KDC produz"><figcaption><p>Com a chave do krbtgt, o atacante produz o que normalmente só o KDC produz</p></figcaption></figure>

| Chave obtida | O que dá para fazer | Nome | Alcance |
|---|---|---|---|
| De uma **conta** | Pedir um TGT como ela | Overpass-the-Hash | O que a conta pode |
| De uma **conta de serviço ou de máquina** | Fabricar service tickets para os serviços dela | Silver Ticket | Aquele serviço, naquela máquina |
| Do **krbtgt** | Fabricar TGTs | Golden Ticket | O domínio inteiro |
| Do **krbtgt** | Alterar um TGT real | Diamond Ticket | O domínio inteiro, de forma mais discreta |
| De um **trust** | Fabricar a referência para outro domínio | Ticket inter-realm | O outro domínio (capítulo [9](trusts.md)) |

## Quebrando tickets fora da rede: Kerberoasting

Duas propriedades já vistas se combinam em um ataque clássico:

- o KDC emite um service ticket para **qualquer** usuário autenticado, sem conferir permissão;
- o ticket vem cifrado com a chave da **conta que roda o serviço**, e essa chave deriva da senha dela.

Logo, qualquer usuário pode obter um bloco de dados cifrado com a senha de uma conta de serviço e **testar senhas contra ele em casa**, sem falar mais com a rede.

<figure><img src="../../.gitbook/assets/ad-fig-27.svg" alt="Kerberoasting. Depois do passo 2, nada mais acontece na rede"><figcaption><p>Kerberoasting. Depois do passo 2, nada mais acontece na rede</p></figcaption></figure>

| O que torna uma conta um bom alvo | Por quê |
|---|---|
| É uma conta de **usuário** com SPN | A senha foi escolhida por uma pessoa. Contas de máquina e gMSAs têm senhas aleatórias longas, inviáveis de quebrar |
| Aceita **RC4** | A quebra de um ticket RC4 é ordens de grandeza mais rápida que a de um AES |
| Tem **privilégios** | Contas de serviço costumam ser administradoras de servidores |

Duas variações usam permissões de escrita sobre o alvo (capítulo [16](../o-metodo-do-atacante/de-uma-permissao-a-um-acesso.md)):

- **Kerberoasting direcionado:** quem tem `GenericWrite` sobre um usuário **atribui um SPN** a ele, pede o ticket e remove o SPN. Qualquer usuário vira alvo.
- **Forçar RC4:** alterar o atributo `msDS-SupportedEncryptionTypes` do alvo para que o KDC emita o ticket com RC4.

Um primo próximo é o **AS-REP Roasting**: contas marcadas como "não exigir pré-autenticação" devolvem, a quem pedir, uma resposta cifrada com a chave do próprio usuário, que também pode ser atacada offline. Nem é preciso ter uma conta no domínio.

### Na prática: Kerberoasting, do alvo à senha

São três passos, cada um com uma ferramenta. O **PowerView** acha as contas de usuário que têm SPN (o módulo ActiveDirectory faz a mesma busca, filtrando pelo atributo `servicePrincipalName`). O **Rubeus** pede o service ticket e já o grava no formato que os quebradores de senha leem. O **John the Ripper**, quebrador de senhas de código aberto, testa uma lista de senhas contra esse arquivo, fora da rede.

```powershell
# 1. achar as contas de usuário com SPN
Get-DomainUser -SPN | select samaccountname,serviceprincipalname
# 2. pedir o ticket de UM alvo e gravar o resultado em arquivo
Rubeus.exe kerberoast /user:svc-sql /simple /rc4opsec /outfile:hashes.txt
# 3. offline: testar uma lista de senhas contra o arquivo
john.exe --wordlist=<lista de senhas> hashes.txt
```

No passo 2, `/user:` limita o pedido a uma conta, `/rc4opsec` só pede tickets de contas que aceitam RC4 (as que têm AES habilitado são ignoradas) e `/simple` grava um hash por linha. Se o John devolver uma senha, ela é a senha de `svc-sql`: calcule as chaves (capítulo [4](credenciais-e-sessoes-de-logon.md)) e peça um TGT como ela. Os comandos das duas variações com permissão de escrita estão no capítulo [16](../o-metodo-do-atacante/de-uma-permissao-a-um-acesso.md).

{% hint style="warning" %}
**Rastro**

Um usuário pedindo tickets para muitos serviços em sequência, ainda mais com RC4, é uma detecção clássica. A forma discreta é pedir um alvo por vez e só de contas que já aceitam RC4.
{% endhint %}


## Algoritmos: por que só AES

Um ticket pode ser cifrado com **RC4** (cuja chave é o próprio hash NT) ou com **AES**. O RC4 é fraco, e pedidos com RC4 em ambientes modernos são um sinal clássico de ataque. A Microsoft está retirando o RC4 dos Domain Controllers.

Daí o hábito: trabalhar sempre com **chaves AES256**, pedir tickets com AES e evitar tudo o que dependa de RC4.

## PKINIT: Kerberos com certificado

No passo 1 do fluxo, a prova de identidade é um timestamp cifrado com a chave derivada da senha. O Kerberos aceita outra prova no lugar: uma **assinatura feita com uma chave privada**, acompanhada de um certificado. Isso é o **PKINIT**.

<figure><img src="../../.gitbook/assets/ad-fig-28.svg" alt="PKINIT. A senha não participa: a prova é a posse da chave privada"><figcaption><p>PKINIT. A senha não participa: a prova é a posse da chave privada</p></figcaption></figure>

Duas consequências:

- **Um certificado é uma credencial completa**, independente da senha. Trocar a senha da conta não invalida o certificado.
- O KDC devolve também o **hash NT** da conta. As ferramentas chamam essa extração de *UnPAC-the-Hash*.

Como o KDC decide que um certificado corresponde a uma conta é o assunto do capítulo [8](certificados.md), e é ali que moram as brechas.

### Na prática: pedir um TGT com um certificado

Duas ferramentas fazem o PKINIT a partir de um arquivo `.pfx`, que junta o certificado e a chave privada. O **keycred** é um binário para Windows; o **certipy** é uma ferramenta Python, usada no Linux ou no WSL. As duas gravam o TGT em arquivo e mostram o hash NT que o KDC devolve.

```powershell
# Windows: keycred
keycred.exe auth -u BR.ACME.LOCAL/bruno --pfx bruno.pfx --dc dc-br01.br.acme.local
# Linux ou WSL: certipy
certipy auth -k -pfx bruno.pfx -dc-ip <IP do DC>
# no WSL, apontar as ferramentas Python para o ticket obtido
export KRB5CCNAME=<arquivo.ccache>
```

O keycred entrega o ticket em `.ccache`. Para usar esse ticket no Windows, converta para `.kirbi` e injete, como no bloco sobre listar e injetar tickets. O Rubeus também aceita um certificado no `asktgt`; a linha está na Referência de comandos, no fim da apostila. Como conseguir um certificado em nome de outra conta fica para o capítulo [8](certificados.md).

## Resumo do capítulo

{% hint style="success" %}
**Em uma frase**

Kerberos é uma cadeia de tickets cifrados com a chave de quem os lê. O KDC só confere se o TGT foi cifrado com a chave do krbtgt, e o serviço só confere se o ticket foi cifrado com a sua. Quem tem a chave escreve a identidade.
{% endhint %}

{% hint style="warning" %}
**Erro comum**

"Se eu consegui o ticket, eu tenho acesso." Não. O KDC emite tickets para qualquer um. Ter o ticket significa só que você pode **apresentá-lo**; o serviço ainda decide com base no PAC.
{% endhint %}
