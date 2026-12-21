# 🗣️ Soft Skills

Para aqueles que têm dificuldade de comunicação, dentro do servidor há a possibilidade de marcar/combinar calls para treinar conversação, seja em inglês ou simulando uma entrevista em português, a fim de aprimorar cada vez mais a habilidade de se expressar de forma clara e concisa e impulsionar o desempenho em possíveis processos seletivos.

## <mark style="color:purple;">Perguntas possíveis de serem feitas em entrevistas de emprego</mark>

<details>

<summary>Entrevista com RH</summary>

* Geralmente uma conversa muito aberta sobre uma infinidade de assuntos;&#x20;
* Fala brevemente sobre o currículo que você enviou -> Para depois juntar os tópicos conversados e repassar para o líder técnico;&#x20;
* Avaliação de Soft Skills(Inglês, comunicação, liderança, trabalho em equipe);
* Algumas perguntas que também podem ser comumente feitas:
  * "Quais você considera ser seus pontos fortes?"
  * "Quais você considera ser seus pontos fracos?"
  * "Qual a maior dificuldade que você enfrentou e o que aprendeu com ela?"
  * "O que você acha que deveria aprimorar a fim de evoluir profissionalmente?"
  * "Quais atividades técnicas você está exercendo atualmente?"
  * "O que você almeja em um time?"

</details>

<details>

<summary>Teste Técnico</summary>

Tipos de tecnologias (testes):&#x20;

* Web, em muitíssimo primeiro lugar;&#x20;
* Penteste de Rede;&#x20;
* Mobile.&#x20;

\
Possíveis cenários:&#x20;

* Uma aplicação de teste de vulnerabilidades feita pela própria empresa;&#x20;
* Uma aplicação de teste de vulnerabilidades encontrada na internet (GitHub);&#x20;
* Desafios de CTF feitos pela empresa;&#x20;
* Desafios de CTF encontrados na internet.&#x20;

\
\
O que vai ser avaliado:&#x20;

* Soft Skills (inglês, comunicação, liderança, trabalho em equipe);
* A quantidade de desafios resolvidos ou vulnerabilidades encontradas;&#x20;
* A forma com que você resolveu ou encontrou as vulnerabilidades;&#x20;
* O relatório entregue por você&#x20;
  * Gramática, e todos os elementos textuais colocados por você;&#x20;
  * Se for uma aplicação, será vista a criticidade que você atribuiu à vuln;&#x20;
  * As provas colocadas (imagens, quanto mais imagens melhor, etc);&#x20;
  * A forma que você explica o passo a passo de reproduzir a vulnerabilidade no relatório;&#x20;
  * Como você escreveu a mitigação da vuln;
  * Oratória da explicação do seu relatório.&#x20;

</details>

<details>

<summary>Entrevista com o time técnico</summary>

Exemplos de perguntas gerais:

* "Explique a vulnerabilidade X e como mitigá-la."
  * E aí, para responder isso, você precisa saber para quem está explicando:
    * &#x20;Para um cliente que é analista de segurança: XSS é uma vulnerabilidade em que um atacante consegue executar JavaScript no navegador da vítima, e a correção é tratar os dados na saída (encoding de acordo com o contexto) e validar a entrada (com uma allowlist, explicando o porquê de não usar uma blocklist). Um WAF e uma Content Security Policy ajudam como camadas extras, mas não substituem a correção no código. _Focar mais na solução._
    * Para uma pessoa leiga (gestor de outra área): XSS é uma falha que permite a um atacante agir dentro do navegador de quem usa o sistema, como se fosse a própria pessoa, podendo roubar a conta e os dados dela. A correção é feita no código da aplicação, tratando os dados que ela exibe. _Explicar do jeito mais humano possível, usando termos fáceis._ _Focar no impacto._

<!---->

* "Quais os tipos de tecnologias que você já tentou explorar, e quais as tecnologias que você tem mais afinidade?"
* "Conte pra gente uma vulnerabilidade inesquecível que você explorou" (HackTheBox, CTF, etc.)
* "Para que serve X Header ou X flag no Cookie(HttpOnly, Secure)?"
* "Conte pra gente alguma pós exploração que você realizou";
* "Como você lida com as dificuldades?"&#x20;
* "Conte pra gente algo que você não conseguiu resolver, e o porquê"&#x20;
  * Pode ser: Desafio de CTF, alguma experiência num trabalho anterior.
* "Conte pra gente algo que você se arrependeu de ter feito num trabalho anterior";
* "Conte pra gente algo que você teve dificuldade, mas conseguiu contornar a situação e resolver";

</details>

<details>

<summary>Perguntas específicas referentes ao teste técnico realizado</summary>

* "Como você resolveu tal vulnerabilidade?"
* "O que você sugere como correção de tal vulnerabilidade? Fora essa correção, você pode sugerir mais alguma coisa?"
* "Qual foi a vulnerabilidade que você teve mais dificuldade para explorar?"
* "Por que você colocou essa vulnerabilidade como crítica? Tem algum motivo específico?"
* "Qual a vulnerabilidade que você mais gosta ou tenta primeiro?"

</details>
