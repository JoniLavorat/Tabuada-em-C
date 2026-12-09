# 🔢 Tabuada em C

![Linguagem C](https://img.shields.io/badge/linguagem-C-00599C?style=for-the-badge&logo=c&logoColor=white)

Programa interativo de linha de comando escrito em **linguagem C** que calcula a **tabuada de multiplicação** de qualquer número, até o multiplicador que o usuário escolher. Conta com **validação de entrada** e permite calcular várias tabuadas seguidas, sem precisar reiniciar o programa.

Um projeto para praticar entrada e saída de dados, laços de repetição, condicionais e tratamento de entradas inválidas.

---

## ✨ Funcionalidades

- Solicita um número inteiro e o multiplicador final da tabuada
- Usa o tipo `long long`, aceitando valores bem maiores que os do tipo `int`
- Exibe a tabuada de 1 até o multiplicador escolhido, no formato `número x multiplicador = resultado`
- Valida a entrada: aceita apenas números inteiros e rejeita letras e caracteres extras (como `5abc` ou `3.5`)
- Exige que o multiplicador seja maior que 0
- Pergunta se o usuário deseja calcular outra tabuada (`1` para sim, `0` para não) e repete a pergunta até receber uma resposta válida

## 💻 Código-fonte

```c
#include <stdio.h>

int main()
{

    long long numero, multiplicador;
    long long continuar = 1;

    while (continuar == 1)
    {
        printf("Digite um numero:");

        if (scanf("%lld", &numero) != 1)

        {
            printf("Desculpe, digite apenas numeros!\n");
            while (getchar() != '\n')
                ;
            continue;
        }
        if (getchar() != '\n')
        {
            printf("Desculpe, digite apenas numeros!\n");
            while (getchar() != '\n')
                ;
            continue;
        }

        printf("Ate qual multiplicador voce quer calcular? ");

        if (scanf("%lld", &multiplicador) != 1)
        {
            printf("Desculpe, digite apenas numeros!\n");
            while (getchar() != '\n')
                ;
            continue;
        }
        if (getchar() != '\n')
        {
            printf("Desculpe, digite apenas numeros!\n");
            while (getchar() != '\n')
                ;
            continue;
        }

        if (multiplicador > 0)
        {
            for (long long i = 1; i <= multiplicador; i++)
            {
                long long resultado = numero * i;
                printf("%lld x %lld = %lld\n", numero, i, resultado);
            }
        }

        else

            printf("O multiplicador deve ser maior que 0\n");
        while (1)
        {
            printf("\nDeseja calcular outra tabuada? (1 - Sim / 0 - Nao): ");
            if (scanf("%lld", &continuar) != 1 || getchar() != '\n')
            {
                printf("Opcao invalida! Digite apenas 1 ou 0.\n");
                while (getchar() != '\n')
                    ;
                continue;
            }

            if (continuar == 1 || continuar == 0)
            {
                break;
            }

            printf("Opcao invalida! Digite apenas 1 ou 0.\n");
        }
    }

    printf("Saindo do programa...\n");
    return 0;
}
```

## 🧠 Como funciona

1. **Variáveis:** `numero`, `multiplicador` e `continuar` são do tipo `long long`. `continuar` começa com `1` para que o programa entre no laço principal.
2. **Laço principal:** `while (continuar == 1)` mantém o programa rodando enquanto o usuário quiser calcular novas tabuadas.
3. **Leitura do número:** `scanf("%lld", &numero)` retorna `1` quando consegue ler um inteiro; qualquer outro retorno indica entrada inválida. Em seguida, `getchar() != '\n'` verifica se sobrou algum caractere depois do número (como em `5abc`). Nos dois casos, o programa exibe uma mensagem, limpa o restante da linha com `while (getchar() != '\n');` e o `continue` volta ao início do laço.
4. **Leitura do multiplicador:** passa pela mesma validação do número.
5. **Cálculo e exibição:** se `multiplicador > 0`, o `for` percorre `i` de 1 até `multiplicador` e imprime `numero * i`. Caso contrário, o programa avisa que o multiplicador deve ser maior que 0.
6. **Nova tabuada?:** o programa pergunta `1 - Sim / 0 - Nao`. O `while (1)` interno repete a pergunta até a resposta ser `1` ou `0`, quando então executa o `break`.
7. **Encerramento:** quando `continuar` vale `0`, o laço principal termina, o programa exibe `Saindo do programa...` e finaliza com `return 0`.

### Validação de entrada

| Situação | Comportamento |
|---|---|
| Letras no lugar do número ou do multiplicador (`abc`) | Exibe `Desculpe, digite apenas numeros!` e recomeça pedindo o número |
| Caracteres extras depois do número (`5abc`, `3.5`) | Mesmo comportamento: a entrada é rejeitada |
| Multiplicador igual a `0` ou negativo | Exibe `O multiplicador deve ser maior que 0` e segue para a pergunta de continuar |
| Resposta diferente de `1` ou `0` na pergunta final | Exibe `Opcao invalida! Digite apenas 1 ou 0.` e repete a pergunta |

## 🖥️ Exemplo de execução

```text
Digite um numero:abc
Desculpe, digite apenas numeros!
Digite um numero:7
Ate qual multiplicador voce quer calcular? 3
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21

Deseja calcular outra tabuada? (1 - Sim / 0 - Nao): 1
Digite um numero:5
Ate qual multiplicador voce quer calcular? 0
O multiplicador deve ser maior que 0

Deseja calcular outra tabuada? (1 - Sim / 0 - Nao): 0
Saindo do programa...
```

## 📦 Pré-requisitos

- Um compilador C compatível com **C99 ou superior** (necessário por causa do tipo `long long` e da declaração de variável dentro do `for`), como **GCC** ou **Clang**
- Um terminal para compilar e executar o programa

## 🚀 Como compilar e executar

1. Baixe ou clone este repositório e entre na pasta do projeto.

2. Compile o código:

   ```bash
   gcc tabuada.c -o tabuada
   ```

3. Execute o programa:

   ```bash
   # Linux e macOS
   ./tabuada

   # Windows
   tabuada.exe
   ```

## 📁 Estrutura do projeto

```text
.
├── tabuada.c
└── README.md
```

## 📚 Conceitos praticados

- Variáveis `long long` e o especificador de formato `%lld`
- Entrada de dados com `scanf` e verificação do seu valor de retorno
- Limpeza do buffer de entrada com `getchar`
- Estruturas condicionais `if` / `else`
- Laços `while` e `for`, com `continue` e `break`
- Validação de entradas do usuário
- Retorno de `main` com `return 0`

## 🔧 Possíveis melhorias

- Tratar o fim da entrada (EOF, com `Ctrl+D` no Linux/macOS ou `Ctrl+Z` no Windows), que hoje pode deixar o programa preso nos laços que limpam o buffer
- Detectar overflow em `numero * i`: ultrapassar o limite do tipo `long long` é comportamento indefinido em C
- Limitar o valor máximo do multiplicador, evitando tabuadas gigantescas
- Pedir apenas o multiplicador novamente quando só ele for inválido, em vez de recomeçar pelo número
- Separar o código em funções (por exemplo, leitura da entrada e impressão da tabuada) para facilitar a manutenção

## 👤 Autor

**Walter Lavorat** — [@JoniLavorat](https://github.com/JoniLavorat)
