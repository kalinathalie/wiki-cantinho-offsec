# 4. Credenciais e sessões de logon

## O que é uma credencial

Uma credencial é qualquer coisa que **prova que você é uma conta**. A senha é só a forma mais conhecida. O AD aceita várias, e todas derivam umas das outras ou se equivalem:

<figure><img src="../../.gitbook/assets/ad-fig-16.svg" alt="A senha nunca viaja pela rede. O que é usado são os valores derivados dela"><figcaption><p>A senha nunca viaja pela rede. O que é usado são os valores derivados dela</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/ad-fig-17.svg" alt="As chaves AES dependem também de um &quot;salt&quot;, formado pelo domínio e pelo nome da conta"><figcaption><p>As chaves AES dependem também de um "salt", formado pelo domínio e pelo nome da conta</p></figcaption></figure>

| Credencial | O que é | Validade |
|---|---|---|
| **Senha** | O segredo original | Até ser trocada |
| **Hash NT** | MD4 da senha | Até a senha ser trocada |
| **Chaves AES** | Derivadas da senha e do salt | Até a senha ser trocada |
| **Ticket Kerberos** | Prova emitida pelo KDC | Horas (padrão: 10 h, renovável por 7 dias) |
| **Certificado** | Chave privada + certificado de uma CA confiável | A validade do certificado (meses ou anos), **mesmo que a senha mude** |

{% code title="O salt usado para derivar a chave AES" %}
```
Usuário     ana  em  br.acme.local    →  salt = BR.ACME.LOCAL + ana
Computador  SRV-WEB$                  →  salt = BR.ACME.LOCAL + host + srv-web.br.acme.local

Regra: domínio em MAIÚSCULAS; para máquinas (e contas gerenciadas), "host" + nome completo em minúsculas.
Por isso, para calcular uma chave AES a partir da senha, a ferramenta precisa do usuário E do domínio.
```
{% endcode %}

{% hint style="success" %}
**Em uma frase**

Para o sistema, **ter o hash ou a chave é o mesmo que ter a senha**. Você não precisa descobrir a senha de ninguém; precisa obter um dos valores derivados dela.
{% endhint %}

### Na prática: calcular as chaves a partir de uma senha

O **Rubeus** é um binário .NET que faz tudo o que envolve Kerberos: calcular chaves, pedir, extrair e injetar tickets. O verbo `hash` executa a derivação das figuras acima. O cálculo é local e nada vai para a rede; por isso ele precisa que você informe o usuário e o domínio, que formam o salt.

```powershell
# conta de usuário
Rubeus.exe hash /user:bruno /password:<senha> /domain:br.acme.local
# conta de computador: o $ no fim do nome faz o salt seguir a regra das máquinas
Rubeus.exe hash /user:srv-web$ /password:<senha> /domain:br.acme.local
```

{% code title="Rubeus hash (resumido)" %}
```
[*] Input username             : bruno
[*] Input domain               : br.acme.local
[*] Salt                       : BR.ACME.LOCALbruno
[*]       rc4_hmac             : <hash NT>
[*]       aes128_cts_hmac_sha1 : <chave AES128>
[*]       aes256_cts_hmac_sha1 : <chave AES256>
```
{% endcode %}

A linha `rc4_hmac` é o hash NT. A `aes256_cts_hmac_sha1` é a chave que os demais comandos da apostila recebem em `/aes256:`. Confira o salt: com o domínio errado, as chaves AES saem erradas e o KDC recusa o pedido.

## NTLM

O NTLM é o protocolo antigo, de desafio e resposta. Ele ainda existe porque o Kerberos nem sempre é possível.

<figure><img src="../../.gitbook/assets/ad-fig-18.svg" alt="Autenticação NTLM. A resposta é o desafio cifrado com o hash NT, então o hash basta"><figcaption><p>Autenticação NTLM. A resposta é o desafio cifrado com o hash NT, então o hash basta</p></figcaption></figure>

O que tirar da figura:

- A senha não é necessária: o cálculo do passo 3 usa **só o hash NT**. Daí o **Pass-the-Hash**.
- O servidor não valida sozinho: ele pergunta ao DC. Não há ticket nem lista de grupos viajando.
- O NTLM é usado quando o Kerberos não funciona: acesso **por endereço IP** (não há nome de serviço para pedir ticket), máquinas fora do domínio, ou quando não existe caminho de confiança resolvível entre os domínios.

Ambientes modernos restringem o NTLM e o monitoram. Por isso o trabalho ofensivo atual usa quase só Kerberos e chaves AES, e recorre ao NTLM quando não há alternativa.

## NTLM relay: repassando uma autenticação

O NTLM tem uma fraqueza que o Kerberos não tem: **nada na troca amarra a autenticação ao servidor de destino**. Quem recebe uma tentativa de logon pode repassá-la, em tempo real, a outro servidor, e este acredita que está falando com a vítima.

<figure><img src="../../.gitbook/assets/ad-fig-19.svg" alt="NTLM relay. O atacante não descobre a senha nem o hash: só repassa as mensagens"><figcaption><p>NTLM relay. O atacante não descobre a senha nem o hash: só repassa as mensagens</p></figcaption></figure>

São precisos dois ingredientes:

| Ingrediente | Como se consegue |
|---|---|
| **Uma autenticação chegando até você** | Uma isca (um atalho `.lnk` ou documento, em uma pasta que alguém ou algum processo abre, apontando para o seu endereço), ou coerção (capítulo [6](delegacao-kerberos.md)) |
| **Um serviço alvo que aceite o repasse** | Um que não exija **assinatura** nem vinculação de canal: LDAP sem assinatura obrigatória, o enrollment web do AD CS, SMB sem assinatura |

O que o atacante faz com a sessão depende do serviço. Repassando para o **LDAP** de um DC, ele altera o diretório com os direitos da vítima: concede a si mesmo uma permissão, cria uma conta de computador, configura uma delegação.

Os limites: não dá para repassar a autenticação de volta para a própria máquina de origem, e a assinatura obrigatória (em LDAP e SMB) ou a proteção estendida de autenticação fecham a porta.


## A sessão de logon e o LSASS

Quando alguém se autentica em uma máquina, o Windows cria uma **sessão de logon**, identificada por um número (o **LUID**). As credenciais daquela sessão ficam guardadas no processo **LSASS**, para que o usuário não precise digitar a senha a cada acesso.

<figure><img src="../../.gitbook/assets/ad-fig-20.svg" alt="Uma máquina tem várias sessões de logon ao mesmo tempo, cada uma com as próprias credenciais"><figcaption><p>Uma máquina tem várias sessões de logon ao mesmo tempo, cada uma com as próprias credenciais</p></figcaption></figure>

Esta é a razão de ser da extração de credenciais: **quem é administrador de uma máquina tem acesso ao que está guardado para todas as sessões dela**. Se uma administradora de domínio fez logon ali, a identidade dela está na memória.

## Tipos de logon: quem deixa credencial para trás

Nem toda forma de entrar em uma máquina deixa credenciais reutilizáveis nela. Esta tabela é uma das mais úteis da apostila:

| Tipo | Nome | Exemplo | Deixa credencial reutilizável no destino? |
|---|---|---|---|
| 2 | Interactive | Logon no console | **Sim** |
| 10 | RemoteInteractive | RDP | **Sim** |
| 5 | Service | Serviço rodando com uma conta | **Sim** (e a senha fica nos LSA Secrets) |
| 4 | Batch | Tarefa agendada | **Sim** |
| 9 | NewCredentials | `runas /netonly` | **Sim**, na máquina de origem |
| 3 | Network | Acesso a compartilhamento, WinRM, `winrs` | **Não** |

Duas conclusões:

- **Onde procurar credenciais:** em máquinas onde alguém fez logon interativo, por RDP, ou onde serviços e tarefas rodam com contas de domínio.
- **Por que administradores usam logon de rede:** administrar por WinRM não deixa a credencial do administrador no servidor.

## O problema do double hop

O logon de rede (tipo 3) não deixa credencial no destino. Isso protege o administrador, mas cria uma limitação:

<figure><img src="../../.gitbook/assets/ad-fig-21.svg" alt="Double hop. O servidor B não tem nenhuma credencial da Ana para apresentar ao servidor C"><figcaption><p>Double hop. O servidor B não tem nenhuma credencial da Ana para apresentar ao servidor C</p></figcaption></figure>

Esse é o motivo de várias coisas que parecem arbitrárias: comandos que funcionam na sua máquina e falham dentro de uma sessão remota; a necessidade de "abrir uma sessão já com a identidade certa" em vez de saltar de dentro de outra; e a existência da **delegação Kerberos** (capítulo [6](delegacao-kerberos.md)), que é a solução oficial para esse problema.

## Logon tipo 9: duas identidades no mesmo processo

O tipo 9 (*NewCredentials*) merece atenção porque é o que as ferramentas usam o tempo todo.

<figure><img src="../../.gitbook/assets/ad-fig-22.svg" alt="Um processo criado com logon tipo 9 tem uma identidade local e outra na rede"><figcaption><p>Um processo criado com logon tipo 9 tem uma identidade local e outra na rede</p></figcaption></figure>

Consequências práticas:

- Em um processo desses, `whoami` continua mostrando o usuário original. Isso **não significa** que não funcionou.
- Para ver quem você é **na rede**, liste os tickets da sessão (`klist`).
- Criar esse tipo de processo com um ticket já pronto exige ser administrador local, porque envolve gravar em outra sessão de logon.

### Na prática: criar um processo com outra identidade de rede

O caminho depende da credencial que você tem. Com a **senha**, o `runas /netonly` do próprio Windows basta e não exige privilégio. Com uma **chave AES**, o Rubeus pede o TGT e o injeta em um processo novo, ou o **Mimikatz** (capítulo [15](../o-metodo-do-atacante/extracao-de-credenciais.md)) cria o processo já com a chave. Os dois últimos exigem prompt elevado.

```powershell
# com a senha: sem privilégio; a senha é pedida na hora
runas /user:acme.local\carla /netonly cmd
# com a chave AES256: pede um TGT e o injeta em um processo novo e visível
Rubeus.exe asktgt /user:carla /domain:acme.local /aes256:<chave aes256> /opsec /createnetonly:C:\Windows\System32\cmd.exe /show /ptt
# o mesmo com o Mimikatz
mimikatz.exe "sekurlsa::pth /user:carla /domain:acme.local /aes256:<chave aes256> /run:cmd.exe" "exit"
# no processo novo: whoami não muda; os tickets mostram quem você é na rede
klist
```

O `runas /netonly` não confere a senha ao criar o processo: uma senha errada só dá erro no primeiro acesso à rede. No Rubeus, `/createnetonly` cria o processo com logon tipo 9, `/show` deixa a janela à vista e `/opsec` faz o pedido se parecer com o de um cliente Windows comum. Pedir um TGT para a **sessão atual**, sem processo novo e sem privilégio, é assunto do capítulo [5](kerberos.md).

## Onde os segredos ficam guardados

| Local | O que guarda | Como se chega lá |
|---|---|---|
| **LSASS** (memória) | Credenciais das sessões de logon ativas | Administrador local |
| **SAM** (registro) | Contas **locais** da máquina | Administrador local |
| **LSA Secrets** (registro) | Senhas de contas de serviço, senha da conta de máquina | SYSTEM |
| **DPAPI** (disco) | Senhas salvas, chaves privadas, tokens | O próprio usuário, ou quem tiver a chave dele |
| **NTDS.dit** (nos DCs) | Os segredos de **todas** as contas do domínio | Direito de replicação, ou acesso ao DC |

O capítulo [15](../o-metodo-do-atacante/extracao-de-credenciais.md) volta a cada um, incluindo o que as defesas modernas tiram do alcance.

## Resumo do capítulo

{% hint style="success" %}
**Em uma frase**

Credencial é qualquer valor que prova uma identidade: senha, hash, chave, ticket ou certificado. Elas ficam guardadas por sessão de logon, e só alguns tipos de logon as deixam na máquina de destino.
{% endhint %}
