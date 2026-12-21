# 19. Como a defesa responde

Saber como a defesa pensa serve a dois propósitos: escolher o que evitar, e saber recomendar correções. A ideia central é que não existe uma configuração que "conserte" o AD. O que existe é **arquitetura**, para limitar o estrago, e **sinais**, para perceber cedo.

## O padrão por trás de quase todo ataque

Revendo a Parte III, quase todos os caminhos têm a mesma forma: **uma credencial ou um direito de nível alto ficou ao alcance de algo de nível mais baixo**. Um administrador de domínio fez logon em um servidor comum. Um grupo grande ganhou escrita sobre uma conta de serviço. O servidor de sincronização ficou acessível ao helpdesk.

A resposta da defesa é separar os níveis.

## O modelo de camadas

<figure><img src="../../.gitbook/assets/ad-fig-95.svg" alt="O modelo de camadas. Uma credencial de uma camada nunca deve ser usada em uma camada inferior"><figcaption><p>O modelo de camadas. Uma credencial de uma camada nunca deve ser usada em uma camada inferior</p></figcaption></figure>

| Regra | Efeito |
|---|---|
| Uma conta de uma camada **não faz logon** em camadas inferiores | A credencial dela nunca fica em uma máquina menos protegida |
| Uma conta de uma camada **não controla** camadas superiores | Comprometer um servidor não leva aos DCs |

Repare no que entra na camada 0: não só os DCs, mas **tudo o que pode se tornar um DC por tabela**: a PKI, a sincronização com a nuvem, as ferramentas de gerenciamento.

A Microsoft substituiu esse modelo pelo *Enterprise Access Model*, que fala em planos (controle, gerenciamento, dados) e inclui a nuvem, dentro de uma estratégia de *Zero Trust*: verificar explicitamente, usar o menor privilégio e **assumir a violação**. O princípio de separação é o mesmo.

## Proteger os administradores

| Medida | O que ela impede |
|---|---|
| **Poucos** administradores de domínio | Menos alvos |
| Administradores de domínio **só fazem logon em DCs** | Credenciais deles não ficam em outras máquinas |
| **Nunca** rodar um serviço como administrador de domínio | A senha ficaria no registro do servidor |
| Marcar como **"sensível, não pode ser delegada"** | Não pode ser personificada por delegação |
| **Estação de administração dedicada** (PAW) | A administração não acontece na máquina onde se lê e-mail |
| **LAPS** | A senha de administrador local não se repete |

O grupo **Protected Users** aplica várias dessas restrições de uma vez:

| Para membros do grupo | Consequência para o atacante |
|---|---|
| O hash NT não fica em cache; sem autenticação NTLM | Nada de Pass-the-Hash |
| Kerberos só com AES | Nada de RC4 |
| **Sem delegação** de nenhum tipo | Não pode ser personificado por S4U |
| TGT de no máximo 4 horas, sem renovação | Tickets roubados expiram rápido |

Duas ressalvas: não serve para contas de serviço e de computador (as credenciais delas sempre estarão na máquina), e precisa ser testado antes de aplicar a administradores, pelo risco de bloqueio.

## Administração no tempo e no escopo certos

- **JIT (*Just In Time*):** o privilégio é concedido por tempo determinado. O AD suporta associação temporária a grupos: o usuário entra no grupo e sai sozinho depois de um prazo.
- **JEA (*Just Enough Administration*):** o usuário se conecta a um ponto de acesso restrito e só pode executar os comandos (e parâmetros) autorizados, sem ser administrador da máquina.

{% code title="Associação temporária a um grupo" %}
```
Add-ADGroupMember -Identity 'Domain Admins' -Members operador -MemberTimeToLive (New-TimeSpan -Minutes 60)

Depois de 60 minutos, a associação expira sozinha. Um ticket emitido nesse período também expira junto.
```
{% endcode %}

## Isolar em outra floresta

Como a fronteira de segurança é a floresta, o isolamento mais forte é colocar a administração **em outra floresta**: o modelo de floresta administrativa (*bastion*, *red forest* ou ESAE) do capítulo [9](../como-o-ad-funciona/trusts.md). As contas privilegiadas vivem lá; a produção confia nela; e a autenticação seletiva restringe quem entra.

A Microsoft deixou de recomendar esse modelo como padrão em 2021, em favor da estratégia baseada em nuvem, mas ele continua em uso e continua sendo cobrado.

## O que cada controle impede, e o que sobra

| Controle | Impede | O que o atacante ainda tem |
|---|---|---|
| **Credential Guard** | Roubo de hashes e TGTs da memória | Service tickets, segredos do registro, DPAPI, navegador |
| **Controle de aplicação** | Execução de código não autorizado | Regras frouxas na política |
| **EDR** | Ferramentas e comportamentos conhecidos | Ações que parecem legítimas, lentas e fora do host |
| **Sensores de identidade** | Reconhecimento em massa, replicação indevida, tickets forjados | Tráfego pelo serviço web, identidades que replicam por função |
| **LAPS** | Reutilização de senha local | Delegação ampla do direito de leitura |
| **gMSA** | Kerberoasting | Delegação ampla da leitura; a chave raiz |
| **Filtragem de SIDs** | SIDs privilegiados entre florestas | Grupos personalizados, membros externos, permissões cruzadas |
| **Mapeamento forte de certificados** | Imitar outra conta mudando o próprio nome | Templates em que o solicitante escreve tudo |

Nenhum controle é inútil e nenhum é suficiente. Cada um fecha uma porta e desloca o atacante para a seguinte.

## Detectar: os sinais que não dependem da técnica

Técnicas mudam; alguns sinais permanecem:

| Sinal | Pega |
|---|---|
| **Acesso a um ativo de nível alto a partir de um de nível baixo** | Qualquer ticket forjado ou reutilizado |
| **Replicação pedida por quem não é DC** | DCSync |
| **Um usuário consultando o diretório inteiro** | Enumeração |
| **Certificado em que o solicitante difere do sujeito** | Abusos de template |
| **Alteração de atributos sensíveis** (delegação, chaves públicas, sucessão de dMSA) | RBCD, Shadow Credentials, BadSuccessor |
| **Processo de sistema gerando shell** (banco de dados, servidor web) | Execução por serviço comprometido |
| **Qualquer toque em um objeto isca** | Reconhecimento e uso de credenciais plantadas |

O último é o **engano** (capítulo [11](../as-defesas/o-que-as-defesas-enxergam.md)). Para que a leitura de um objeto isca gere alerta, a auditoria de acesso ao diretório precisa estar habilitada (evento 4662).

## Do ataque à recomendação

| Ataque | O que recomendar |
|---|---|
| Direitos amplos para grupos grandes | Auditar ACLs com as mesmas ferramentas do atacante; remover delegações sem dono |
| Leitura de LAPS ou gMSA por muitos | Delegar só a quem administra aquelas máquinas |
| BadSuccessor | Manter os DCs atualizados; restringir a criação de objetos em OUs; monitorar dMSAs novas |
| Kerberoasting | Contas de serviço gerenciadas; senhas longas; só AES |
| NTLM relay | Assinatura obrigatória em LDAP e SMB; proteção estendida de autenticação; restringir NTLM |
| Delegação irrestrita e coerção | Remover a delegação irrestrita; desligar o spooler nos DCs; contas privilegiadas não delegáveis |
| Delegação restrita | Tratar a conta com delegação como tão sensível quanto o destino |
| RBCD | Cota de criação de máquinas em zero; contas privilegiadas não delegáveis; auditar o atributo |
| Shadow Credentials | Auditar alterações no atributo de chaves |
| ESC1 | Tirar do template a opção de o solicitante informar o nome; exigir aprovação; restringir quem pede |
| ESC3 | Restringir quem pode obter o certificado de agente; limitar em nome de quem um agente pode pedir |
| Controle de aplicação por caminho | Remover as regras padrão; preferir assinatura; tratar a GPO que o distribui como sensível |
| GPO e filtro WMI | Auditar quem pode editar GPOs, filtros e o que está ligado a Sites |
| Sincronização com a nuvem | Tratar o servidor como camada 0 |
| Filho → raiz | Não tem correção: isolar em florestas distintas o que precisa de isolamento |
| SID History entre florestas | Não habilitar sem necessidade; manter a quarentena |
| Bancos ligados | Não usar contas administrativas em links; desligar execução de comandos |
| Membros externos e Shadow Principals | Revisar periodicamente; proteger a floresta administrativa como camada 0 |
| Persistência | Trocar o krbtgt duas vezes; inventariar certificados; tratar o incidente como da floresta |

{% hint style="success" %}
**Em uma frase**

A defesa de AD é separar níveis de privilégio, reduzir o que foi delegado e vigiar os sinais que não mudam com a ferramenta: nível baixo acessando nível alto, replicação indevida e alteração de atributos sensíveis.
{% endhint %}
