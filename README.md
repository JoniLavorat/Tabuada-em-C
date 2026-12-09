# Tabuada em C

Programa interativo de linha de comando escrito em C que calcula a tabuada de multiplicação de um número até o multiplicador escolhido. O programa valida as entradas e permite calcular várias tabuadas seguidas.

## Estrutura

```text
.
├── c/
│   └── TabuadaemC.c
└── README.md
```

## Funcionalidades

- solicita um número inteiro e o multiplicador final;
- usa `long long` para trabalhar com valores maiores que `int`;
- exibe a tabuada até o multiplicador escolhido;
- rejeita letras e caracteres extras na entrada;
- exige multiplicador maior que zero;
- permite calcular outras tabuadas sem reiniciar o programa.

## Compilar e executar

Com GCC:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic c/TabuadaemC.c -o tabuada
```

Linux e macOS:

```bash
./tabuada
```

Windows (MinGW):

```powershell
.\\tabuada.exe
```

## Conceitos praticados

- variáveis `long long` e especificador `%lld`;
- entrada com `scanf` e verificação do valor de retorno;
- limpeza do buffer com `getchar`;
- estruturas condicionais `if` / `else`;
- laços `while` e `for`;
- `continue` e `break`;
- validação de entradas do usuário.

## Autor

**Walter Lavorat** — [@JoniLavorat](https://github.com/JoniLavorat)
