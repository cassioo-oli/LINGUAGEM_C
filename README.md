# 🧠 Linguagem C — Guia Prático

![C](https://img.shields.io/badge/Linguagem-C-blue)
![Status](https://img.shields.io/badge/Status-Em%20Estudo-yellow)
![Nível](https://img.shields.io/badge/Nível-Iniciante%20a%20Intermediário-green)
![Compilador](https://img.shields.io/badge/Compilador-GCC-red)

> Um guia introdutório à linguagem C, abordando conceitos fundamentais, diferenças com Arduino e exemplos práticos.

---

## 📑 Sumário

- [📘 Sobre a Linguagem C](#-sobre-a-linguagem-c)
- [⚖️ Arduino vs C Puro](#️-arduino-vs-c-puro)
- [🚀 Primeiro Programa](#-primeiro-programa)
- [🧑‍💻 Entrada de Dados](#-entrada-de-dados)
- [🔀 Estrutura de Decisão (switch)](#-estrutura-de-decisão-switch)
- [🧠 Conceitos Importantes](#-conceitos-importantes)
- [⚙️ Compilação e Execução](#️-compilação-e-execução)
- [📦 Exemplo Avançado](#-exemplo-avançado)
- [📚 Conclusão](#-conclusão)

---

## 📘 Sobre a Linguagem C

Criada nos anos 70, a linguagem C é amplamente utilizada em:

- Sistemas operacionais  
- Drivers  
- Firmware  
- Sistemas embarcados  

Ela oferece **alto desempenho** e **controle direto sobre o hardware**.

---

## ⚖️ Arduino vs C Puro

| Característica        | Arduino 🟦                  | C Puro ⚫                     |
|----------------------|---------------------------|------------------------------|
| Facilidade           | Alta                      | Média                        |
| Controle             | Baixo                     | Total                        |
| Compilação           | Automática                | Manual (GCC)                 |
| Hardware             | Abstraído                 | Direto                       |
| Estrutura principal  | `setup()` / `loop()`      | `main()`                     |

---

## 🚀 Primeiro Programa

```c
#include <stdio.h>

int main() {
    printf("Hello World\n");
    return 0;
}
```

### 🔍 Explicação

- `stdio.h` → Biblioteca de entrada/saída  
- `main()` → Ponto de entrada  
- `printf()` → Exibe texto  
- `return 0` → Execução bem-sucedida  

---

## 🧑‍💻 Entrada de Dados

```c
#include <stdio.h>

int main() {
    char nome[50];
    int idade;
    
    printf("Digite seu nome: ");
    scanf("%s", nome);
    
    printf("Digite sua idade: ");
    scanf("%d", &idade);
    
    printf("Olá, %s! Você tem %d anos.\n", nome, idade);
    
    return 0;
}
```

---

## 🔀 Estrutura de Decisão (switch)

```c
#include <stdio.h>

int main() {
    char cmd;

    printf("Escolha a cor (R/V/A): ");
    scanf(" %c", &cmd);

    switch(cmd) {
        case 'R':
            printf("LED rosa ligado\n");
            break;

        case 'V':
            printf("LED vermelho ligado\n");
            break;

        case 'A':
            printf("LED amarelo ligado\n");
            break;

        default:
            printf("Opção inválida\n");
    }

    return 0;
}
```

---

## 🧠 Conceitos Importantes

### 🔹 Ponteiros

```c
#include <stdio.h>

int main() {
    int x = 10;
    int *p = &x;

    printf("Valor de x: %d\n", x);
    printf("Endereço de x: %p\n", p);
    printf("Valor apontado por p: %d\n", *p);

    return 0;
}
```

---

### 🔹 Arrays

```c
#include <stdio.h>

int main() {
    int numeros[5] = {1, 2, 3, 4, 5};

    for(int i = 0; i < 5; i++) {
        printf("%d\n", numeros[i]);
    }

    return 0;
}
```

---

### 🔹 Funções

```c
#include <stdio.h>

int soma(int a, int b) {
    return a + b;
}

int main() {
    int resultado = soma(5, 3);
    printf("Resultado: %d\n", resultado);

    return 0;
}
```

---

## ⚙️ Compilação e Execução

### 🛠️ Usando GCC

```bash
gcc programa.c -o programa
./programa
```

---

## 📦 Exemplo Avançado

### 🔸 Calculadora Simples

```c
#include <stdio.h>

int main() {
    float a, b;
    char op;

    printf("Digite: número operador número (ex: 5 + 3): ");
    scanf("%f %c %f", &a, &op, &b);

    switch(op) {
        case '+':
            printf("Resultado: %.2f\n", a + b);
            break;
        case '-':
            printf("Resultado: %.2f\n", a - b);
            break;
        case '*':
            printf("Resultado: %.2f\n", a * b);
            break;
        case '/':
            if(b != 0)
                printf("Resultado: %.2f\n", a / b);
            else
                printf("Erro: divisão por zero\n");
            break;
        default:
            printf("Operador inválido\n");
    }

    return 0;
}
```

---

## 📚 Conclusão

A linguagem C é poderosa e essencial para quem quer:

- Entender como o computador funciona internamente  
- Trabalhar com sistemas embarcados  
- Ter controle total sobre memória e desempenho  

💡 **Dica:** Dominar C facilita aprender várias outras linguagens como C++, Java e até Python (em nível conceitual).

---
