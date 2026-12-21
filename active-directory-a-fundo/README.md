---
description: >-
  Uma apostila para entender como o Active Directory funciona por dentro, por
  que os ataques dão certo e como as defesas enxergam isso.
---

# 🏰 Active Directory a fundo

{% hint style="info" %}
**Esta trilha é um aprofundamento, e não um pré-requisito.** Ela é maior e mais densa do que o resto da wiki. Faça depois de passar por [Windows e Active Directory](../pentestes-comuns/windows-e-active-directory/) e por [Network](../pentestes-comuns/network.md), quando você decidir que quer se especializar em infraestrutura. Não precisa ter pressa nem ler tudo de uma vez.
{% endhint %}

## Por que ela existe

Active Directory é o assunto em que mais gente trava. Os materiais mais conhecidos são ótimas coleções de comandos, mas quase nenhum explica o que está acontecendo por trás, então você copia um comando, ele funciona (ou não) e fica sem saber por quê.

Aqui o caminho é o contrário. Cada página parte do **problema que o recurso resolve**, mostra **como ele funciona**, dá um **exemplo** e só então mostra **onde está a brecha**. As ferramentas e os comandos aparecem no meio do caminho, em seções "Na prática", logo depois do conceito que eles colocam em uso, e estão todos reunidos em uma [referência](apendices/referencia-de-comandos.md) para consulta.

## Como ela está organizada

| Parte | O que você aprende | Pergunta que ela responde |
| --- | --- | --- |
| [**I. Como o Active Directory funciona**](como-o-ad-funciona/) | A estrutura do diretório, permissões, autenticação, delegação, certificados, trusts e nuvem | "O que é isso e por que existe?" |
| [**II. As defesas**](as-defesas/) | O que cada camada de defesa observa e como se opera sob elas | "Quem está me vendo?" |
| [**III. O método do atacante**](o-metodo-do-atacante/) | Enumerar, ganhar acesso, extrair credenciais, converter permissões em acesso, atravessar fronteiras e persistir | "O que eu faço com o que tenho?" |
| [**Apêndices**](apendices/) | Referência de comandos, perguntas de revisão e glossário | "Como eu reviso?" |

A ordem é proposital. A Parte I quase não fala de ataque: ela constrói o modelo mental. Quando os ataques aparecem, na Parte III, eles são consequência direta do que você já entendeu.

{% hint style="success" %}
**Se o tempo for curto:** os capítulos [1](como-o-ad-funciona/o-diretorio.md), [3](como-o-ad-funciona/permissoes.md), [4](como-o-ad-funciona/credenciais-e-sessoes-de-logon.md) e [5](como-o-ad-funciona/kerberos.md) são a base de todo o resto, e já mudam a forma como você enxerga um laboratório de AD. O restante pode ser lido conforme o assunto aparecer nos seus estudos.
{% endhint %}

## Como ler

* Cada capítulo segue o mesmo caminho: **o problema que o recurso resolve → como funciona → um exemplo → onde está a brecha → resumo**. Ao longo dele, as seções **"Na prática"** mostram a ferramenta e o comando que fazem aquilo que o texto acabou de explicar.
* As **figuras** mostram o fluxo ou a estrutura. Leia a figura antes do texto que a segue. Nelas, o que aparece em vermelho é o ponto de abuso.
* Os blocos com título (como _Objeto no diretório_ ou _Pseudocódigo_) são **ilustrações**: mostram como algo se parece ou qual lógica o sistema aplica. Não são para executar.
* Os blocos sem título são **comandos reais**. Neles, os programas aparecem pelo nome (`Rubeus.exe ...`). Em um ambiente com defesas, binários são lançados por um carregador em memória e scripts PowerShell rodam pelo InvisiShell: o [capítulo 12](as-defesas/operando-sob-defesa.md) explica os dois, e os demais mostram só a parte da ferramenta. Os nomes são os das ferramentas públicas, mas os binários originais são reconhecidos pelas defesas: antes de usar, cada um precisa ser modificado e recompilado, o que o mesmo capítulo ensina.
* Os quadros coloridos trazem analogias, exemplos, erros comuns, o rastro que uma ação deixa para a defesa e o resumo de cada tópico em uma frase.
* Para testar se você entendeu, use as [perguntas de revisão](apendices/perguntas-de-revisao.md).

## O cenário dos exemplos

Os exemplos usam uma empresa fictícia, a **Acme**.

<figure><img src="../.gitbook/assets/ad-cenario.svg" alt="O cenário fictício usado nos exemplos"><figcaption><p>O cenário fictício usado nos exemplos desta trilha</p></figcaption></figure>

**Ana** é o ponto de partida de quase todo exemplo: uma usuária comum do domínio `br.acme.local`, sem nenhum privilégio. Sempre que o texto perguntar "o que um atacante faria?", pense em alguém que controla a conta e o computador da Ana.

## O que você precisa saber antes

O que está nas seções anteriores desta wiki: usar o terminal (Linux e Windows), [redes](../conhecimento-basico/redes-de-computadores/), o que são [Hashes e criptografia simétrica e assimétrica](../metodologia-do-penteste/senhas-e-criptografia/) e os [serviços Windows](../pentestes-comuns/windows-e-active-directory/) mais comuns. Mesmo assim, a Parte I revê tudo desde a base, porque o objetivo é entender o mecanismo, não só reconhecer o nome do ataque.

## Onde praticar

Ler não substitui praticar. Os laboratórios indicados em [Plataformas de Estudo](../pentestes-comuns/windows-e-active-directory/plataformas-de-estudo.md) servem para isso, em especial o GOAD, que é gratuito. Uma boa forma de estudar é ler um capítulo e depois procurar, no laboratório, o recurso que ele descreve.
