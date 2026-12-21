# 11. O que as defesas enxergam

## Bloquear é diferente de registrar

A primeira distinção: algumas defesas **impedem** a ação na hora; outras só **registram**, para que alguém (ou algum sistema) perceba depois.

| | Prevenção | Detecção |
|---|---|---|
| O que faz | Bloqueia a ação | Deixa acontecer e registra |
| Você percebe? | Sim: dá erro | **Não**: tudo parece ter funcionado |
| Exemplos | Antivírus, AMSI, controle de aplicação, Credential Guard | Logs, EDR, sensores nos DCs |

A segunda coluna é a perigosa. Ser bloqueado é um incômodo; ser registrado sem saber é o que encerra uma operação.

## Onde cada sensor mora

A pergunta mais útil sobre qualquer defesa é **onde ela roda**, porque isso define se dá para mexer nela.

<figure><img src="../../.gitbook/assets/ad-fig-56.svg" alt="Quanto mais &quot;fora&quot; do seu processo o sensor está, menos você consegue interferir nele"><figcaption><p>Quanto mais "fora" do seu processo o sensor está, menos você consegue interferir nele</p></figcaption></figure>

Guarde a leitura desta figura: **o que roda dentro do seu processo pode ser neutralizado por você; o que roda fora só pode ser evitado**. Toda a Parte II é uma aplicação disso.

## AMSI: o conteúdo na hora da execução

**O problema que ele resolve.** O antivírus tradicional analisa **arquivos**. Um script baixado e executado direto da memória nunca vira arquivo. E mesmo um script em arquivo pode estar tão ofuscado que não lembra nada conhecido.

**A ideia.** O **AMSI** (*Antimalware Scan Interface*) faz o programa que vai executar o conteúdo **entregá-lo ao antivírus antes de executar**. Como isso acontece no último instante, o conteúdo já está na forma final.

{% code title="Por que ofuscar o texto não engana o AMSI" %}
```
O que está no arquivo:      iex ([Text.Encoding]::UTF8.GetString([Convert]::FromBase64String('SW52b2tlLU1p...')))
                                   ↓ o PowerShell decodifica e manda executar o resultado
O que o AMSI recebe:        Invoke-Mimikatz -DumpCreds
                                   ↑ texto puro, pronto para comparar com assinaturas
```
{% endcode %}

<figure><img src="../../.gitbook/assets/ad-fig-57.svg" alt="O caminho de um script até o veredito. O AMSI é só a interface; quem julga é o antivírus"><figcaption><p>O caminho de um script até o veredito. O AMSI é só a interface; quem julga é o antivírus</p></figcaption></figure>

Quem usa o AMSI: PowerShell, o motor de scripts do Windows (VBScript e JScript), macros do Office e o **runtime do .NET** quando carrega um programa a partir da memória.

**A fraqueza estrutural.** Olhe a figura: a `amsi.dll` e o código que decide chamá-la estão **dentro do processo que está sendo vigiado**. Quem executa código naquele processo pode alterar a memória dele. O AMSI é um sensor valioso, mas não é uma barreira: a própria Microsoft não o classifica como fronteira de segurança.

## Os logs do PowerShell

O PowerShell tem três mecanismos de registro. Nenhum bloqueia; todos **contam o que você fez**.

| Log | O que registra | Onde |
|---|---|---|
| **Script Block Logging** | O texto de cada bloco de script executado, já desofuscado | Evento 4104 |
| **Module Logging** | Cada comando chamado e seus parâmetros | Evento 4103 |
| **Transcription** | Tudo o que aparece no console: entrada e saída | Arquivos de texto |

{% code title="Um evento de Script Block Logging" %}
```
Log Name : Microsoft-Windows-PowerShell/Operational
Event ID : 4104
Level    : Warning                                      ← "Warning" = o próprio PowerShell achou suspeito
Message  : Creating Scriptblock text (1 of 1):
           $f = [Ref].Assembly.GetType('...AmsiUtils').GetField('amsiInitFailed','NonPublic,Static')
           ScriptBlock ID: 7f3c1e2a-...
```
{% endcode %}

Um detalhe que pega muita gente: mesmo com o Script Block Logging **desligado**, o PowerShell registra sozinho os blocos que contêm termos suspeitos (reflection, chamadas a funções de memória, nomes ligados a evasão).

{% hint style="warning" %}
**Erro comum**

"PowerShell é o `powershell.exe`." Não. O PowerShell é a biblioteca `System.Management.Automation.dll`; o executável é só um hospedeiro. Os controles de segurança moram na biblioteca, então valem para qualquer programa que a carregue, e é nela que as técnicas de evasão atuam.
{% endhint %}

## Constrained Language Mode

O **CLM** é um modo restrito da linguagem PowerShell: sem acesso arbitrário a tipos .NET, sem reflection, sem carregar código compilado. Ele é ligado automaticamente quando há uma política de controle de aplicação em modo de bloqueio.

O CLM importa por um motivo específico: **a maior parte das técnicas de evasão do PowerShell depende de reflection**. Em CLM elas simplesmente não executam. Por outro lado, os módulos assinados pela Microsoft continuam funcionando normalmente.

### Na prática: ver em que modo de linguagem a sessão está

O próprio PowerShell guarda o modo da sessão em uma variável interna, então não é preciso ferramenta nenhuma. Vale conferir logo ao entrar em uma máquina por sessão remota: o modo que conta é o da máquina de **destino**, não o da sua.

```powershell
$ExecutionContext.SessionState.LanguageMode
ConstrainedLanguage
```

O valor normal é `FullLanguage`. `ConstrainedLanguage` quase sempre quer dizer que aquela máquina tem controle de aplicação em modo de bloqueio. O passo seguinte é descobrir qual (WDAC ou AppLocker, adiante) e ler a política.

## O antivírus

O Microsoft Defender observa em vários momentos:

| Momento | O que analisa |
|---|---|
| Ao gravar ou abrir um **arquivo** | Assinaturas e heurística sobre o conteúdo |
| Via **AMSI** | Scripts e programas .NET carregados da memória |
| Na **memória** | Varreduras disparadas por comportamento suspeito |
| No **comportamento** | Sequências de ações (abrir o LSASS, injetar em outro processo) |
| Na **nuvem** | Arquivos desconhecidos são enviados para análise; o resultado vira assinatura para todos |

A **Tamper Protection** impede que o antivírus seja desligado por comando ou por registro, mesmo por um administrador.

A maior parte do que se faz contra o antivírus mira o primeiro item, a **assinatura**: a ferramenta é reconhecida por trechos de bytes e por textos característicos. Mudar esses trechos faz a ferramenta deixar de ser reconhecida. Isso não afeta a análise de comportamento.

## ETW: a telemetria do sistema

O **ETW** (*Event Tracing for Windows*) é o mecanismo pelo qual componentes do Windows emitem eventos detalhados sobre o que fazem. Vários produtos de segurança se alimentam dele.

Dois provedores importam aqui:

- O do **runtime .NET**, que informa cada programa carregado, **com o nome**. Um programa conhecido carregado da memória fica registrado mesmo sem nunca ter existido em disco. Esses eventos são emitidos **de dentro do processo**.
- O **Threat Intelligence**, emitido **pelo kernel**, que relata operações sensíveis de memória. Esse não é alcançável a partir de um processo comum.

## Controle de aplicação (WDAC)

O antivírus trabalha com uma **lista de proibidos**: tudo roda, menos o que é reconhecido como ruim. O controle de aplicação inverte a lógica: é uma **lista de permitidos**. Nada roda, a menos que uma regra autorize.

{% code title="A diferença de mentalidade" %}
```
Antivírus            "Isto parece malware?"            sim → bloqueia      não → executa
Controle de aplicação "Isto está na lista de permitidos?"  sim → executa      não → bloqueia
```
{% endcode %}

A força de uma política está nos **tipos de regra** que ela usa:

| Tipo de regra | Permite um arquivo com base em... | Dificuldade de burlar |
|---|---|---|
| **Hash** | O hash exato do arquivo | Muito alta |
| **Publisher** | A assinatura digital (quem assinou) | Alta |
| **Path** | A pasta onde o arquivo está | Baixa, se a pasta for gravável |
| **Atributos do arquivo** | Metadados: nome do produto, nome original, descrição | **Muito baixa** |

{% code title="Uma regra de permissão baseada em atributo (trecho de política convertida para XML)" %}
```
<Allow ID="ID_ALLOW_A_1" FriendlyName="Permitir software de virtualizacao"
       ProductName="Vmware Workstation" />

Leitura: "qualquer executável ou DLL cujo campo Nome do Produto seja este texto pode rodar".
Esse campo é só um texto gravado dentro do arquivo, e pode ser editado.
```
{% endcode %}

A política fica em um arquivo binário na própria máquina (`C:\Windows\System32\CodeIntegrity\`) e pode ser convertida de volta para XML e lida. **Ler a política é o primeiro passo diante de qualquer controle de aplicação**: procure as regras frouxas.

Para confirmar se há uma política em vigor, a classe WMI de Device Guard informa o modo: `0` desligado, `1` auditoria, `2` bloqueio.

### Na prática: confirmar que há WDAC e ler a política

O primeiro sinal costuma ser um erro: um binário comum do Windows se recusa a abrir, com o aviso de que foi bloqueado pela política de Device Guard da organização. A confirmação vem da classe WMI citada acima, lida com um cmdlet nativo. De fora da máquina, a consulta pode ser feita pelo canal de gerenciamento remoto (capítulo [14](../o-metodo-do-atacante/acesso-a-maquinas.md)):

```powershell
winrs -r:srv-web "powershell Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard"
```

{% code title="Os dois campos que informam o modo da política" %}
```
CodeIntegrityPolicyEnforcementStatus         : 2      ← código em modo kernel: bloqueio
UsermodeCodeIntegrityPolicyEnforcementStatus : 2      ← programas e scripts de usuário: bloqueio
```
{% endcode %}

Com acesso administrativo ao alvo, a política é listada pelo compartilhamento administrativo, copiada e convertida em XML **na sua máquina**. A conversão é feita pelo `CIPolicyParser.ps1`, um script PowerShell público cuja função `ConvertTo-CIPolicy` desfaz a compilação do arquivo binário.

```powershell
dir \\srv-web.br.acme.local\c$\Windows\System32\CodeIntegrity
copy \\srv-web.br.acme.local\c$\Windows\System32\CodeIntegrity\SiPolicy.p7b <pasta local>
. .\CIPolicyParser.ps1
ConvertTo-CIPolicy -BinaryFilePath <pasta local>\SiPolicy.p7b -XmlFilePath <pasta local>\politica.xml
```

`SiPolicy.p7b` é o nome usual do arquivo de política; pode haver outros na mesma pasta. No XML, leia as regras `Allow` uma a uma e pergunte de cada uma: "eu consigo produzir um arquivo que satisfaça isto?". Uma regra como a do exemplo acima é a resposta. O que fazer com ela está no capítulo [12](operando-sob-defesa.md).

## AppLocker: o antecessor

O **AppLocker** é o controle de aplicação mais antigo do Windows e ainda é muito comum. A lógica é a mesma (lista de permitidos), mas ele é mais simples e mais frágil que o WDAC.

| | AppLocker | WDAC |
|---|---|---|
| Onde é aplicado | Por um serviço em modo usuário | Pelo kernel |
| Um administrador local consegue contornar? | **Sim** | Não facilmente |
| A Microsoft o trata como fronteira de segurança? | Não | Sim |
| Como é distribuído | Por **GPO** | Arquivo de política (por GPO, MDM ou local) |
| Efeito no PowerShell | Liga o Constrained Language Mode | Idem |

As regras são organizadas em coleções (executáveis, scripts, instaladores, bibliotecas) e podem permitir por **assinatura**, por **caminho** ou por **hash**. O ponto fraco clássico são as **regras padrão**, que a maioria das organizações mantém:

{% code title="As regras padrão do AppLocker e a brecha que elas deixam" %}
```
Executáveis:   todos podem rodar o que estiver em  C:\Windows\*  e  C:\Program Files\*
Scripts:       todos podem rodar o que estiver em  C:\Windows\*  e  C:\Program Files\*
               administradores podem rodar tudo

A regra confia no CAMINHO. Quem consegue gravar em uma pasta permitida, executa.
Um administrador local grava em C:\Program Files.   E há subpastas de C:\Windows graváveis por usuários comuns.
```
{% endcode %}

Três consequências práticas:

- **Ler a política é o primeiro passo**, como no WDAC. Ela fica no registro (`HKLM\Software\Policies\Microsoft\Windows\SrpV2`) e pode ser listada com `Get-AppLockerPolicy -Effective`.
- **Em Constrained Language Mode, um script não pode ser carregado na sessão para depois chamar as funções.** A chamada da função precisa estar **dentro** do script, que então é executado de um caminho permitido.
- **Como o AppLocker vem por GPO, quem pode editar a GPO pode desligá-lo** (capítulo [16](../o-metodo-do-atacante/de-uma-permissao-a-um-acesso.md)). É eficaz e nada discreto.

### Na prática: verificar se há AppLocker e ler as regras

As regras chegam por GPO e ficam gravadas no registro da máquina, uma subchave por coleção (`Exe`, `Script`, `Msi`, `Dll`, `Appx`). Dá para lê-las com o `reg.exe`, que mora em `C:\Windows` e por isso costuma estar liberado, ou com o cmdlet oficial do AppLocker.

```powershell
# a chave tem subchaves? então há política
reg query HKLM\Software\Policies\Microsoft\Windows\SrpV2
# o XML de uma regra
reg query HKLM\Software\Policies\Microsoft\Windows\SrpV2\Script\<id da regra>
# todas as regras em vigor
Get-AppLockerPolicy -Effective | select -ExpandProperty RuleCollections
```

{% code title="Uma regra padrão, como o cmdlet a mostra" %}
```
PathConditions : {%PROGRAMFILES%\*}
Name           : (Default Rule) All scripts located in the Program Files folder
UserOrGroupSid : S-1-1-0                         ← o grupo Todos (Everyone)
Action         : Allow
```
{% endcode %}

Procure, nas regras por caminho, uma pasta em que a sua identidade consiga gravar. Como usar essa pasta está no capítulo [12](operando-sob-defesa.md).

## Regras de redução de superfície (ASR)

As regras **ASR** (*Attack Surface Reduction*) são um conjunto de bloqueios comportamentais do Defender, ligados um a um. Cada regra proíbe um **comportamento** associado a ataques, independentemente de o programa ser conhecido.

| Exemplo de regra | O que impede |
|---|---|
| Bloquear roubo de credenciais do LSASS | Processos comuns abrindo a memória do LSASS |
| Bloquear criação de processos vinda de PsExec e de comandos WMI | Execução remota por esses dois canais |
| Bloquear executáveis que não atendam a critérios de idade ou prevalência | Binários novos e raros |
| Bloquear aplicativos do Office de criar processos filhos | Macros que lançam comandos |

Cada regra pode estar em modo de bloqueio ou só de auditoria, e aceita **exclusões por caminho**. Essas exclusões são o que um atacante procura: um binário lançado a partir de uma pasta excluída não é avaliado pela regra.


## Credential Guard

O Credential Guard protege as credenciais guardadas no LSASS usando virtualização. Os segredos saem do LSASS e passam a viver em um processo isolado, o **LsaIso**, em um ambiente que o sistema operacional normal não consegue ler.

<figure><img src="../../.gitbook/assets/ad-fig-58.svg" alt="Com Credential Guard, o LSASS guarda só referências. Os segredos ficam do outro lado do hipervisor"><figcaption><p>Com Credential Guard, o LSASS guarda só referências. Os segredos ficam do outro lado do hipervisor</p></figcaption></figure>

| Protege | Não protege |
|---|---|
| Hashes NT de contas de domínio | **Service tickets** |
| Chaves Kerberos de contas de domínio | Credenciais protegidas por **DPAPI** |
| **TGTs** | **LSA Secrets** e **SAM** |
| | Senhas e cookies de **navegador** |

Ele vem habilitado por padrão no Windows 11 e no Server 2025, e não pode ser usado em Domain Controllers. O capítulo [15](../o-metodo-do-atacante/extracao-de-credenciais.md) mostra o que resta para extrair.

### Na prática: saber se o Credential Guard está ativo

Duas consultas nativas respondem. A primeira diz se ele está **rodando** agora; a segunda mostra **como** foi configurado.

```powershell
(Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard).SecurityServicesRunning
1
reg query HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v LsaCfgFlags
```

Na primeira, `1` significa Credential Guard em execução, e `0`, nenhum serviço de segurança por virtualização. Na segunda, o valor `0x2` é a habilitação padrão, **sem trava de UEFI**: a configuração mora só no registro, e um administrador local consegue desligá-la e reiniciar a máquina. Com trava de UEFI, mexer no registro não basta. Vale conferir antes de qualquer tentativa contra o LSASS: com o Credential Guard ativo, hashes e chaves aparecem em branco no dump.

Um recurso relacionado é a **LSA Protection**: o LSASS passa a rodar como processo protegido, e nem administradores conseguem abrir a memória dele por meios comuns.

## EDR: a diferença é a correlação

Um **EDR** (*Endpoint Detection and Response*) coleta continuamente o que acontece na máquina e envia para análise central. O que o distingue do antivírus não é ver mais, é **juntar**.

<figure><img src="../../.gitbook/assets/ad-fig-59.svg" alt="Nenhum destes eventos, sozinho, dispararia um antivírus. Juntos, formam um padrão"><figcaption><p>Nenhum destes eventos, sozinho, dispararia um antivírus. Juntos, formam um padrão</p></figcaption></figure>

Como o EDR obtém os eventos:

<figure><img src="../../.gitbook/assets/ad-fig-60.svg" alt="Um hook de EDR em modo usuário. A chamada passa pela inspeção antes de chegar ao kernel"><figcaption><p>Um hook de EDR em modo usuário. A chamada passa pela inspeção antes de chegar ao kernel</p></figcaption></figure>

- **Hooks em modo usuário:** o EDR altera o início de funções sensíveis nas bibliotecas do sistema, **dentro de cada processo**. Como estão no seu processo, podem ser removidos ou contornados.
- **Sensores de kernel:** avisos do próprio sistema sobre criação de processos, carregamento de bibliotecas, abertura de handles e operações de memória. Esses **não** dependem de nada dentro do seu processo.
- **Linha de comando e árvore de processos:** o que foi executado, com que argumentos e por quem.

### Na prática: descobrir se há EDR em uma máquina

O `Invoke-EDRChecker` é um script PowerShell público que procura sinais de produtos de segurança conhecidos. Apontado para uma máquina remota, nas mãos de uma identidade com acesso administrativo a ela, ele se limita a três coisas: processos em execução, pastas de instalação comuns e serviços instalados. Costuma bastar.

```powershell
. .\Invoke-EDRChecker.ps1
Invoke-EDRChecker -Remote -ComputerName srv-web
```

{% code title="Antivírus e EDR aparecem como serviços diferentes (trecho)" %}
```
[!] Checking running services of srv-web.br.acme.local
[-] Name=WinDefend; DisplayName=Windows Defender Antivirus Service                         ← o antivírus
[-] Name=Sense; DisplayName=Windows Defender Advanced Threat Protection Service        ← o agente do EDR
```
{% endcode %}

Saber disso **antes** de entrar muda o plano. Em uma máquina só com antivírus, basta não ser reconhecido. Em uma com EDR, cada ação conta para o padrão.

{% hint style="success" %}
**Em uma frase**

Contra um EDR, o problema não é uma ação ser detectada: é o **conjunto** das suas ações formar um padrão reconhecível.
{% endhint %}

## Sensores de identidade nos Domain Controllers

O **Microsoft Defender for Identity (MDI)** instala sensores nos DCs e observa o tráfego de autenticação e as consultas ao diretório. A análise acontece na nuvem.

| O que ele procura | Exemplos |
|---|---|
| **Reconhecimento** | Enumeração em massa por LDAP, listagem de sessões |
| **Credenciais comprometidas** | Força bruta, pedidos de ticket típicos de Kerberoasting |
| **Movimentação lateral** | Uso de hashes, tickets reutilizados |
| **Dominância de domínio** | Replicação pedida por quem não é DC, tickets forjados |
| **Exfiltração** | Transferências anômalas |

A observação mais importante sobre esse tipo de sensor: ele vê **o que chega aos DCs**. Nada do que você faz na sua máquina muda o que ele enxerga. A única estratégia é falar menos com os DCs e fazer com que o que você fala pareça normal.

## Engano (deception)

Uma defesa barata e eficaz é plantar **iscas**: um usuário com descrição tentadora, uma conta "esquecida" com privilégios, um objeto com permissões generosas. Ninguém legítimo tem motivo para tocar neles. Qualquer leitura detalhada ou uso é, por definição, um atacante.

A isca funciona porque explora a pressa: o atacante vai atrás do alvo mais fácil. A lição para quem ataca é desconfiar do que parece fácil demais e preferir caminhos que passam por objetos em uso real.

## Resumo do capítulo

| Defesa | Vê | Bloqueia? | Mora em | Dá para neutralizar? |
|---|---|---|---|---|
| AMSI | Scripts e programas .NET em memória | Sim | Seu processo | Sim, no processo |
| Logs do PowerShell | Tudo o que o PowerShell executa | Não | Seu processo | Sim, no processo |
| ETW do .NET | Programas carregados | Não | Seu processo | Sim, no processo |
| Hooks de EDR | Chamadas a funções sensíveis | Às vezes | Seu processo | Sim, no processo |
| Antivírus | Arquivos, memória, comportamento | Sim | Sistema | Não: evita-se |
| WDAC | O que pode executar | Sim | Sistema | Não: acha-se uma regra frouxa |
| Credential Guard | Protege segredos do LSASS | Sim | Hipervisor | Só desligando, se permitido |
| Sensores de kernel do EDR | Processos, memória, handles | Às vezes | Kernel | Não: evita-se |
| MDI | Autenticação e consultas nos DCs | Não | Nos DCs | Não: evita-se |
