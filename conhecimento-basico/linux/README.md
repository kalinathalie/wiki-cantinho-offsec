# 🐧 Linux

## <mark style="color:purple;">**INTRODUÇÃO**</mark>

A grande maioria dos servidores na Internet roda Linux, ou seja, se queremos entender a segurança de um servidor, precisamos então no mínimo saber Linux. É de suma importância se habituar com esse sistema operacional, se você não tem domínio, instale imediatamente uma distro, não importa se é Ubuntu, Debian, Arch, Gentoo, Fedora… A mais usada durante um Pentest é a [**Kali**](https://www.kali.org/), mantida pela [**OffSec**](https://www.offsec.com/) (antiga Offensive Security), uma distribuição voltada para pentesting que vem com diversas ferramentas já instaladas, mas não significa que você deva usá-la: ela nada mais é do que um Debian com essas ferramentas, e você pode instalá-las em qualquer outra distribuição.



Sinta-se à vontade para escolher como vai utilizar o sistema operacional, seja instalando diretamente no computador, em Dual-Boot, pelo [**WSL (Windows Subsystem for Linux)**](https://learn.microsoft.com/pt-br/windows/wsl/install), em uma VM (Virtual Machine), etc. Para quem está começando, a VM costuma ser o caminho mais tranquilo: dá para errar à vontade sem risco para o seu computador. Para isso, separamos algumas distribuições famosas para você escolher:

* [**Kali Linux**](https://www.kali.org/) (Debian Based, voltado pra segurança)
* [**Parrot Security**](https://www.parrotsec.org/) (Debian Based, voltado pra segurança)
* [**BlackArch Linux**](https://blackarch.org/) (Arch Based, voltado pra segurança)
* [**Arch Linux**](https://archlinux.org/)
* [**Debian**](https://www.debian.org/)
* [**Linux Mint**](https://linuxmint.com/) (Ubuntu Based)
* [**Ubuntu**](https://ubuntu.com/) (Debian Based)
* [**Fedora**](https://fedoraproject.org/pt-br/)
* [**OpenSUSE**](https://www.opensuse.org/)

## <mark style="color:purple;">**O QUE VOCÊ PRECISA DOMINAR**</mark>

Não precisa virar sysadmin pra trabalhar com segurança, o que você precisa é ficar à vontade no **terminal**. É por ele que quase todas as ferramentas são usadas, e quando você consegue acesso a um servidor o que chega na sua mão é um terminal, sem interface gráfica nenhuma.

O que vem abaixo é o mínimo, e os cursos e plataformas das próximas páginas ensinam cada coisa com calma.

### Navegar e mexer em arquivos

| Comando | Para que serve |
| --- | --- |
| `pwd`, `ls -la`, `cd` | Saber onde você está, listar (inclusive arquivos ocultos) e mudar de pasta |
| `cat`, `less`, `head`, `tail` | Ler arquivos |
| `cp`, `mv`, `rm`, `mkdir` | Copiar, mover, apagar e criar pastas |
| `find / -name "*.conf"` | Procurar arquivos pelo nome |
| `grep -ri "senha" .` | Procurar um texto dentro dos arquivos |
| `file`, `which` | Descobrir o tipo de um arquivo e onde um programa está instalado |
| `man comando` | Ler o manual de qualquer comando |

### Onde ficam as coisas

No Linux tudo fica numa árvore só de pastas, que começa em `/`. Saber mais ou menos o que mora em cada lugar economiza muito tempo quando você cai num servidor que nunca viu.

{% code title="Pastas que você vai visitar o tempo todo" %}
```
/etc        configurações do sistema e dos serviços (passwd, shadow, hosts, ssh/...)
/home       as pastas dos usuários (olhe .ssh, .bash_history, anotações)
/root       a pasta do usuário root
/var/www    onde costumam ficar os sites
/var/log    os logs
/tmp        pasta em que qualquer usuário consegue escrever
/opt        programas instalados à parte
/usr/bin    os programas (comandos) do sistema
```
{% endcode %}

### Usuários e permissões

Todo arquivo tem um **dono**, um **grupo** e três conjuntos de permissão (o que o dono pode, o que o grupo pode e o que o resto pode). O usuário **root** é o administrador e passa por cima de todas elas, e o `sudo` é o comando que deixa um usuário comum executar algo como root, quando ele tem autorização pra isso.

{% code title="Como ler uma linha do ls -l" %}
```
-rwxr-x---  1  ana  devs  512  script.sh

-             tipo: arquivo comum (d = pasta, l = link)
 rwx          o DONO (ana) pode ler, escrever e executar
    r-x       o GRUPO (devs) pode ler e executar
       ---    TODOS os outros: nenhuma permissão
```
{% endcode %}

As letras significam ler (`r`, de _read_), escrever (`w`, de _write_) e executar (`x`). As permissões são alteradas com `chmod`, e o dono com `chown`.

Parece um assunto burocrático, mas é daqui que sai boa parte da [escalação de privilégios](../../metodologia-do-penteste/exploracao-e-pos-exploracao.md) que você vai ver mais pra frente, tipo um arquivo sensível que qualquer um consegue ler, um script do root que você pode alterar ou um `sudo` liberado demais. Dois comandos que valem guardar desde já:

```bash
# o que o meu usuário pode executar como root?
$ sudo -l

# quem sou eu e de quais grupos faço parte?
$ id
```

### Juntando comandos

O terminal fica realmente útil quando você começa a ligar um comando no outro:

```bash
# |  envia a saída de um comando para o próximo
$ cat /etc/passwd | grep bash

# >  grava a saída em um arquivo (>> acrescenta ao final)
$ nmap 10.10.10.5 > resultado.txt

# 2>/dev/null  esconde as mensagens de erro
$ find / -name "*.conf" 2>/dev/null

# &&  roda o segundo comando só se o primeiro der certo
$ mkdir notas && cd notas
```

### Processos, serviços e rede

| Comando | Para que serve |
| --- | --- |
| `ps aux` | Ver os programas em execução, e com qual usuário cada um roda |
| `ss -tlnp` | Ver quais portas a máquina está escutando |
| `ip a` | Ver os endereços IP da máquina |
| `systemctl status nome` | Ver se um serviço está rodando |
| `curl`, `wget` | Fazer requisições web e baixar arquivos |
| `ssh usuario@servidor` | Abrir um terminal em outra máquina |
| `nc` (netcat) | Abrir e receber conexões de rede "na mão" |

### Instalar programas

Nas distribuições baseadas em Debian (Kali, Ubuntu, Parrot), os programas são instalados com o `apt`:

```bash
$ sudo apt update && sudo apt install nmap
```

Não adianta tentar decorar isso tudo lendo. Abre o terminal e vai usando, as [plataformas de estudo](plataformas-de-estudo.md) têm desafios feitos exatamente pra treinar esses comandos.