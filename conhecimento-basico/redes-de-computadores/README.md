# 🌐 Redes de Computadores

Entender como as redes de computadores e seus protocolos funcionam é essencial para uma pessoa analista de segurança. Antes de ser iniciada a listagem de protocolos, é necessário entender que todos eles se encaixam em determinados modelos que ditam as regras de funcionamento, sendo:\
\


<figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

O [TCP/IP](https://pt.wikipedia.org/wiki/TCP/IP), que se trata do acrônimo dos protocolos **TCP (Transmission Control Protocol)** e **IP (Internet Protocol)**, é o responsável pela base de envio e recebimento de dados por toda a internet. A definição oficial ([RFC 1122](https://www.rfc-editor.org/rfc/rfc1122)) tem 4 camadas, mas para estudar é mais comum usar o modelo didático de 5 camadas, que separa a parte física do enlace:

* **5° Camada - Aplicação**: Serviço específico de comunicação de dados em um nível de processo-a-processo. Exemplo: [HTTP](https://pt.wikipedia.org/wiki/HTTP), [HTTPS](https://pt.wikipedia.org/wiki/HTTPS), [FTP](https://pt.wikipedia.org/wiki/FTP), [DNS](https://pt.wikipedia.org/wiki/DNS).
* **4° Camada - Transporte**: Comunicação entre os programas das duas pontas, identificados por **portas**. Exemplo: [TCP](https://pt.wikipedia.org/wiki/TCP) e [UDP](https://pt.wikipedia.org/wiki/Protocolo\_UDP).
* **3° Camada - Rede (Internet)**: Endereçamento IP de origem e de destino e o roteamento dos pacotes entre redes. Exemplo: [IP](https://pt.wikipedia.org/wiki/Protocolo\_de\_Internet) e [ICMP](https://pt.wikipedia.org/wiki/Internet\_Control\_Message\_Protocol) (o protocolo do `ping`). É aqui também que atua o [NAT](https://pt.wikipedia.org/wiki/Network\_address\_translation), que não é um protocolo, e sim a técnica de traduzir endereços privados em públicos.
* **2° Camada - Enlace (Ligação)**: Entrega dos dados dentro da mesma rede local, usando o endereço físico (MAC) das placas, com detecção de erros. Exemplo: [Ethernet](https://pt.wikipedia.org/wiki/Ethernet), [Wi-Fi](https://pt.wikipedia.org/wiki/Wi-Fi).
* **1° Camada - Física**: Especificação dos dispositivos, como hubs e os meios de transmissão, como os cabos de rede.

Na prática as camadas funcionam como envelopes, um dentro do outro. Cada camada coloca as suas informações em volta dos dados da camada de cima, e o nome disso é **encapsulamento**.

<figure><img src="../../.gitbook/assets/roadmap-fig-redes-de-computadores-1.svg" alt="Encapsulamento. Cada camada embrulha os dados da camada de cima com as suas próprias informações"><figcaption><p>Encapsulamento. Cada camada embrulha os dados da camada de cima com as suas próprias informações</p></figcaption></figure>

Já o modelo [OSI](https://www.alura.com.br/artigos/conhecendo-o-modelo-osi) é bastante similar, com a diferença de que a Camada de Aplicação é dividida em 3 partes: **Aplicação, Apresentação** e **Sessão.**\
\
Com o [WireShark](https://www.wireshark.org/) é possível capturar o tráfego de rede e ver na prática como os dados de cada camada aparecem dentro de um pacote:

<figure><img src="../../.gitbook/assets/image (1) (1).png" alt=""><figcaption></figcaption></figure>

Agora vamos dar uma olhada nos principais protocolos:

### IP <a href="#ip" id="ip"></a>

O protocolo **IP** (Internet Protocol) faz parte da camada de rede e é um dos protocolos mais importantes da Internet. Os destinatários das mensagens são determinados por meio dos campos de endereço IP.

Duas coisas valem entender desde já, porque aparecem em todo pentest de rede:

* **Endereços privados e públicos:** as faixas `10.0.0.0/8`, `172.16.0.0/12` e `192.168.0.0/16` só existem dentro de redes internas. É por isso que a rede da sua casa e a de uma empresa podem usar os mesmos endereços.
* **Máscara de rede (CIDR):** o `/24` em `192.168.1.0/24` diz quantos endereços fazem parte daquela rede (neste caso, de `192.168.1.0` a `192.168.1.255`). É assim que um escopo de teste costuma ser passado.

### TCP/UDP <a href="#tcpudp" id="tcpudp"></a>

O protocolo **TCP** (Transmission Control Protocol) é o mais utilizado na camada de transporte para aplicações Web. Em resumo, para estabelecer uma conexão, é utilizado o _three-way handshake_ (acordo de três vias).

<figure><img src="../../.gitbook/assets/image (2) (1).png" alt=""><figcaption></figcaption></figure>

Funciona assim: quem inicia manda um **SYN** ("quero conectar"), o outro lado responde com um **SYN-ACK** ("pode vir") e o primeiro confirma com um **ACK**. Pra quem faz pentest isso interessa bastante, porque é exatamente assim que um scanner descobre portas. Ele manda um SYN e olha o que volta. Se voltar SYN-ACK a porta está **aberta**, se voltar RST está **fechada**, e se não voltar nada é porque tem um firewall no caminho (**filtrada**).

Por não ter _handshake_ nem confirmação de entrega, o **UDP (User Datagram Protocol)** acaba sendo mais rápido, porém **menos confiável**: um pacote pode se perder e ninguém fica sabendo. Por isso ele é usado onde a velocidade importa mais do que receber tudo, como em chamadas de voz e vídeo (**VoIP**, as calls do **Discord**), jogos online e consultas de **DNS**.

Tanto o TCP quanto o UDP usam **portas** (de 0 a 65535) para saber a qual programa entregar os dados. Um servidor web costuma escutar na 80 e na 443, o SSH na 22, e assim por diante. Descobrir quais portas estão abertas em uma máquina é o primeiro passo de quase todo teste.

Algumas portas aparecem tanto que vale a pena reconhecer de cabeça:

| Porta | Serviço | Porta | Serviço |
| --- | --- | --- | --- |
| 21 | FTP | 389 | LDAP |
| 22 | SSH | 445 | SMB |
| 23 | Telnet | 1433 | Microsoft SQL Server |
| 25 | SMTP (e-mail) | 3306 | MySQL |
| 53 | DNS | 3389 | RDP |
| 80 / 443 | HTTP / HTTPS | 5432 | PostgreSQL |
| 88 | Kerberos | 5985 | WinRM |

### DNS <a href="#dns" id="dns"></a>

O **Domain Name System (DNS)** é o que traduz nomes como `exemplo.com` em endereços IP. Ele funciona principalmente sobre UDP, na porta 53. Para segurança ofensiva, o DNS é uma fonte enorme de informação: é por ele que se descobrem os subdomínios e os servidores de uma organização. Vale a pena conhecer os tipos de registro mais comuns:

* **A / AAAA**: o endereço IPv4 / IPv6 de um nome.
* **CNAME**: um apelido que aponta para outro nome.
* **MX**: os servidores de e-mail do domínio.
* **TXT**: texto livre, muito usado para verificações e configurações de e-mail.
* **NS**: os servidores de nomes responsáveis pelo domínio.

### TLS/SSL <a href="#tlsssl" id="tlsssl"></a>

**Transport Layer Security** **(TLS)** e seu antecessor **Secure Sockets Layer** **(SSL)**, são protocolos de segurança projetados para fornecerem segurança nas comunicações sobre uma rede. Eles ficam entre a Camada de Transporte e a de Aplicação, e servem para criptografar os dados da aplicação. O SSL é considerado obsoleto e inseguro: hoje, quando alguém fala "SSL", quase sempre está se referindo ao TLS.

### **HTTP/HTTPS** <a href="#httphttps" id="httphttps"></a>

**Hypertext Transfer Protocol \[Secure] (HTTP\[S])** são protocolos base da comunicação Web e a diferença entre eles é que o **HTTPS** utiliza **TLS** para criptografar a comunicação. É essencial ter total conhecimento sobre os seus métodos: **GET, HEAD, POST, PUT, PATCH, DELETE, TRACE, OPTIONS e CONNECT**. Também é necessário conhecer os principais **Headers** de requisição e resposta, e também os **Status-Code** (códigos de retorno):

* 1xx: Informational (Informação).
* 2xx: Success (Sucesso).
* 3xx: Redirect (Redirecionamento).
* 4xx: Client Error (Erro no cliente).
* 5xx: Server Error (Erro no servidor).

Por baixo do navegador, uma requisição e uma resposta HTTP são só texto:

{% code title="Uma requisição" %}
```
POST /login HTTP/1.1                      ← método, caminho e versão
Host: exemplo.com                         ← para qual site é o pedido
User-Agent: Mozilla/5.0 ...               ← qual programa está pedindo
Cookie: session=8f3a...                   ← identifica quem você é
Content-Type: application/x-www-form-urlencoded

usuario=ana&senha=123456                  ← o corpo: os dados enviados
```
{% endcode %}

{% code title="E a resposta" %}
```
HTTP/1.1 200 OK                           ← o status code
Content-Type: text/html
Set-Cookie: session=8f3a...; HttpOnly     ← o servidor pedindo para guardar um cookie

<html>...                                 ← o corpo: a página
```
{% endcode %}

Todas essas linhas podem ser alteradas por quem envia, e o [pentest Web](../../pentestes-comuns/web.md) vive basicamente disso.

### SSH <a href="#ssh" id="ssh"></a>

**Secure Shell (SSH)** é um protocolo de rede criptografado para operação de serviços de rede de forma segura, sua maior utilização é para obtenção de uma shell em algum servidor para a execução de comandos remotamente.

### FTP <a href="#ftp" id="ftp"></a>

**File Transfer Protocol (FTP)** nada mais é do que um protocolo de transferência de arquivos, onde um **Servidor FTP** pode ser acessado tanto pelo terminal, quanto em navegadores. Um detalhe importante: o FTP não criptografa nada, então usuário, senha e arquivos trafegam em texto claro.



### Juntando tudo <a href="#juntando-tudo" id="juntando-tudo"></a>

Um jeito bom de saber se você entendeu essa página é tentar explicar o que acontece quando alguém acessa um site, porque todos os protocolos daqui aparecem, um depois do outro:

<figure><img src="../../.gitbook/assets/roadmap-fig-redes-de-computadores-2.svg" alt="O que acontece quando você digita https://exemplo.com no navegador"><figcaption><p>O que acontece quando você digita https://exemplo.com no navegador</p></figcaption></figure>

Essa pergunta, aliás, é um clássico de entrevista.

Essas são apenas algumas das milhares de siglas presentes no dia a dia de uma pessoa analista de segurança, quanto mais conhecimento em redes de computadores, melhor.
