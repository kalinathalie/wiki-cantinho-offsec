# 🐉 Engenharia Reversa

Engenharia reversa é descobrir como um programa funciona **sem ter o código-fonte dele**. Você recebe só o arquivo executável e, a partir dele, reconstrói a lógica.

Ela aparece em vários lugares da segurança: na **análise de malware** (o que este arquivo suspeito faz?), na **pesquisa de vulnerabilidades** (onde este programa erra?), no **pentest mobile** (você já fez um pouco disso ao decompilar um APK) e nos desafios de **CTF**.

## <mark style="color:purple;">**O que acontece com o código**</mark>

Quando um programa em C é compilado, o texto que a pessoa escreveu vira instruções de máquina. Os nomes das variáveis, os comentários e a organização original se perdem. A engenharia reversa faz o caminho de volta, até onde der:

<figure><img src="../../.gitbook/assets/roadmap-fig-engenharia-reversa-1.svg" alt="Compilar é um caminho de ida. As ferramentas reconstroem uma aproximação do original"><figcaption><p>Compilar é um caminho de ida. As ferramentas reconstroem uma aproximação do original</p></figcaption></figure>

* O **disassembler** traduz os bytes para **Assembly**, a representação legível das instruções do processador. É uma tradução exata.
* O **decompiler** vai além e tenta reconstruir um código parecido com C. É uma aproximação: ajuda muito, mas às vezes erra.

## <mark style="color:purple;">**Duas formas de analisar**</mark>

| | Análise estática | Análise dinâmica |
| --- | --- | --- |
| **O que é** | Ler o programa sem executar | Executar o programa e observar |
| **Ferramentas** | Ghidra, IDA, Binary Ninja | Debuggers: GDB (com pwndbg), x64dbg |
| **Vantagem** | Você vê o programa inteiro, com calma | Você vê os valores reais, na hora em que são usados |
| **Limite** | Código ofuscado ou muito grande cansa | Você só vê o caminho que o programa percorreu |

Na prática você vai alternando as duas, lê pra entender onde está a parte interessante e depois executa com um debugger pra confirmar o que acontece ali.

## <mark style="color:purple;">**O mínimo de Assembly**</mark>

Assembly assusta bastante no começo, mas pra ler a maior parte dos programas dá pra se virar com poucas instruções. O processador trabalha com **registradores** (pequenas variáveis internas, como `rax`, `rdi` e `rsi`) e com a **pilha** (uma área de memória onde ficam as variáveis locais e os endereços de retorno das funções).

| Instrução | O que faz |
| --- | --- |
| `mov a, b` | Copia o valor de `b` para `a` |
| `add`, `sub` | Soma e subtrai |
| `cmp a, b` / `test a, b` | Compara dois valores (o resultado fica guardado para a instrução seguinte) |
| `jmp` | Pula para outro ponto do programa |
| `je`, `jne`, `jg`, `jl`... | Pula **se** a última comparação deu igual, diferente, maior, menor... É assim que um `if` aparece |
| `call` | Chama uma função |
| `ret` | Volta da função |
| `push`, `pop` | Coloca e tira valores da pilha |

## <mark style="color:purple;">**Um exemplo**</mark>

{% code title="O código original, que você não tem" %}
```c
if (strcmp(senha, "cantinho123") == 0) {
    puts("Acesso liberado");
} else {
    puts("Senha errada");
}
```
{% endcode %}

{% code title="O que o disassembler mostra" %}
```nasm
lea    rsi, [rip+0xe9f]     ; rsi = endereço do texto "cantinho123"
mov    rdi, rax             ; rdi = a senha que você digitou
call   strcmp               ; compara as duas
test   eax, eax             ; o resultado foi zero (são iguais)?
jne    senha_errada         ; se não foi, pula para "Senha errada"
```
{% endcode %}

Mesmo sem o código original dá pra entender o que tá acontecendo. O programa compara o que você digitou com um texto fixo e decide pra onde ir, e isso já mostra dois caminhos pra "vencer", que são ler a senha (ela está guardada dentro do binário) ou alterar o `jne` pra que o programa siga pelo caminho do acesso liberado (o famoso _patch_).

## <mark style="color:purple;">**Por onde começar em um binário**</mark>

Antes de abrir uma ferramenta pesada, três comandos do Linux já respondem muita coisa:

```bash
$ file programa        # que tipo de arquivo é? (ELF ou PE, 32 ou 64 bits...)
$ strings programa     # os textos legíveis que existem dentro do binário
$ ltrace ./programa    # as funções de biblioteca chamadas durante a execução
```

No exemplo acima, o `strings` já mostraria `cantinho123`, e o `ltrace` mostraria a chamada do `strcmp` com os dois valores lado a lado. Só quando isso não basta é que vale abrir o Ghidra.

Engenharia reversa é o assunto daqui que mais exige paciência, e também o que mais recompensa a prática. Comecem por desafios pequenos (os chamados _crackmes_) e vão aumentando aos poucos.

## <mark style="color:purple;">**Simplesmente consuma isso aqui:**</mark>

O livro abaixo, do Mente Binária, é gratuito, em português, e ensina tudo isso do zero:

{% embed url="https://mentebinaria.gitbook.io/engenharia-reversa" %}
