# 🧠 Linguagem C — Guia Prático

![C](https://img.shields.io/badge/Linguagem-C-blue)
![Status](https://img.shields.io/badge/Status-Em%20Estudo-yellow)
![Nível](https://img.shields.io/badge/Nível-Iniciante%20a%20Intermediário-green)
![Compilador](https://img.shields.io/badge/Compilador-GCC-red)

> Um guia introdutório à linguagem C, abordando conceitos fundamentais, estruturas de controle e exemplos práticos.

---

## 📑 Sumário

- [📘 Sobre a Linguagem C](#-sobre-a-linguagem-c)
- [⚖️ Arduino vs C Puro](#️-arduino-vs-c-puro)
- [🚀 Primeiro Programa](#-primeiro-programa)
- [🧑‍💻 Entrada de Dados](#-entrada-de-dados)
- [🔀 Estrutura de Decisão (switch)](#-estrutura-de-decisão-switch)
- [🔁 Estruturas de Repetição](#-estruturas-de-repetição)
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

## 🔁 Estruturas de Repetição

As estruturas de repetição permitem que o computador execute tarefas automaticamente, sem repetir código manualmente.

---

### 🔹 WHILE

A palavra `while` significa **"enquanto"**.  
Ele executa um bloco de código **enquanto a condição for verdadeira**.

> Enquanto for verdadeiro → executa  
> Quando for falso → para  

#### 📌 Exemplo

```c
#include <stdio.h>

int main() {
    int i = 1;

    while(i <= 5) {
        printf("%d\n", i);
        i++;
    }

    return 0;
}
```

---

#### 📌 Soma de números

```c
#include <stdio.h>

int main() {
    int i = 1, soma = 0;

    while(i <= 10) {
        soma = soma + i;
        i++;
    }

    printf("Soma = %d\n", soma);
    return 0;
}
```

---

### 🔹 FOR

O `for` é usado quando sabemos **quantas vezes o código vai se repetir**.

Ele organiza:
- início  
- condição  
- incremento  

👉 Tudo em uma única linha.

> Use `for` → quando sabe o número de repetições  
> Use `while` → quando depende de uma condição  

---

#### 📌 Exemplo: Tabuada do 7

```c
#include <stdio.h>

int main() {
    for(int i = 1; i <= 10; i++) {
        printf("7 x %d = %d\n", i, 7 * i);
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
    printf("Endereço: %p\n", p);
    printf("Valor apontado: %d\n", *p);

    return 0;
}
```

---

### 🔹 Arrays

```c
#include <stdio.h>

int main() {
    int numeros[5] = {1,2,3,4,5};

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
    printf("%d\n", soma(5,3));
    return 0;
}
```

---

## ⚙️ Compilação e Execução

```bash
gcc programa.c -o programa
./programa
```

---

## 📦 Exemplo Avançado

```c
#include <stdio.h>

int main() {
    float a, b;
    char op;

    scanf("%f %c %f", &a, &op, &b);

    switch(op) {
        case '+': printf("%.2f\n", a + b); break;
        case '-': printf("%.2f\n", a - b); break;
        case '*': printf("%.2f\n", a * b); break;
        case '/':
            if(b != 0)
                printf("%.2f\n", a / b);
            else
                printf("Erro\n");
            break;
    }

    return 0;
}
