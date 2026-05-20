![imagem](prof-saulo-santos-revisao-js.jpg)
# Revisão de Aula — JavaScript

## 1. Declaração de Variáveis

No JavaScript moderno, usamos principalmente:

- `let` → variável que pode mudar.
- `const` → valor constante.
- `var` → antiga, evitar em projetos modernos.

```javascript
let nome = "Ana";
const idade = 20;
let altura = 1.70;

console.log(nome);
console.log(idade);
console.log(altura);
```

---

## Tipos de Dados

```javascript
let texto = "JavaScript"; // string
let numero = 10;          // number
let ativo = true;         // boolean
let vazio = null;         // null
let indefinido;           // undefined
```

---

# 2. Funções Matemáticas

JavaScript possui operadores matemáticos básicos:

| Operação | Símbolo |
|---|---|
| Soma | `+` |
| Subtração | `-` |
| Multiplicação | `*` |
| Divisão | `/` |
| Potência | `**` |
| Resto | `%` |

---

## Exemplo Básico

```javascript
let a = 10;
let b = 5;

console.log(a + b);
console.log(a - b);
console.log(a * b);
console.log(a / b);
```

---

# Exercícios Resolvidos — Funções Matemáticas

---

## Exercício 1 — Média de Notas

### Problema
Calcule a média de 3 notas.

### Resolução

```javascript
let nota1 = 7;
let nota2 = 8;
let nota3 = 9;

let media = (nota1 + nota2 + nota3) / 3;

console.log("Média:", media);
```

---

## Exercício 2 — Área do Retângulo

### Problema
Calcule a área de um retângulo.

### Resolução

```javascript
let base = 10;
let altura = 5;

let area = base * altura;

console.log("Área:", area);
```

---

## Exercício 3 — Conversão de Celsius para Fahrenheit

### Fórmula

```text
F = (C * 9/5) + 32
```

### Resolução

```javascript
let celsius = 30;

let fahrenheit = (celsius * 9/5) + 32;

console.log("Temperatura:", fahrenheit);
```

---

# 3. Estruturas de Decisão

Usadas para tomar decisões no código.

## if

```javascript
let idade = 18;

if (idade >= 18) {
    console.log("Maior de idade");
}
```

---

## if/else

```javascript
let nota = 5;

if (nota >= 7) {
    console.log("Aprovado");
} else {
    console.log("Reprovado");
}
```

---

## else if

```javascript
let temperatura = 25;

if (temperatura > 30) {
    console.log("Muito quente");
} else if (temperatura > 20) {
    console.log("Clima agradável");
} else {
    console.log("Frio");
}
```

---

# Exercícios Resolvidos — Estruturas de Decisão

---

## Exercício 1 — Número Positivo ou Negativo

```javascript
let numero = -5;

if (numero >= 0) {
    console.log("Positivo");
} else {
    console.log("Negativo");
}
```

---

## Exercício 2 — Aprovação Escolar

```javascript
let media = 8;

if (media >= 7) {
    console.log("Aprovado");
} else {
    console.log("Reprovado");
}
```

---

## Exercício 3 — Par ou Ímpar

```javascript
let numero = 10;

if (numero % 2 === 0) {
    console.log("Par");
} else {
    console.log("Ímpar");
}
```

---

# 4. Estruturas de Repetição

Permitem repetir tarefas.

---

## for

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

---

## while

```javascript
let contador = 1;

while (contador <= 5) {
    console.log(contador);
    contador++;
}
```

---

## do while

```javascript
let numero = 1;

do {
    console.log(numero);
    numero++;
} while (numero <= 5);
```

---

# Exercícios Resolvidos — Estruturas de Repetição

---

## Exercício 1 — Contagem de 1 a 10

```javascript
for (let i = 1; i <= 10; i++) {
    console.log(i);
}
```

---

## Exercício 2 — Tabuada do 5

```javascript
for (let i = 1; i <= 10; i++) {
    console.log("5 x " + i + " = " + (5 * i));
}
```

---

## Exercício 3 — Soma dos Números de 1 a 100

```javascript
let soma = 0;

for (let i = 1; i <= 100; i++) {
    soma += i;
}

console.log("Soma:", soma);
```

---

# 5. Funções

Funções organizam e reutilizam código.

---

## Função Simples

```javascript
function saudacao() {
    console.log("Olá!");
}

saudacao();
```

---

## Função com Parâmetros

```javascript
function soma(a, b) {
    return a + b;
}

console.log(soma(10, 5));
```

---

## Arrow Function

```javascript
const multiplicar = (a, b) => {
    return a * b;
};

console.log(multiplicar(2, 3));
```

---

# Exercícios Resolvidos — Funções

---

## Exercício 1 — Função de Dobro

```javascript
function dobro(numero) {
    return numero * 2;
}

console.log(dobro(5));
```

---

## Exercício 2 — Função de Média

```javascript
function media(a, b, c) {
    return (a + b + c) / 3;
}

console.log(media(7, 8, 9));
```

---

## Exercício 3 — Função Verificar Maior

```javascript
function maior(a, b) {
    if (a > b) {
        return a;
    } else {
        return b;
    }
}

console.log(maior(10, 7));
```

---

# 6. Programação Orientada a Objetos (POO)

A POO organiza o programa em objetos.

---

## Classe e Objeto

```javascript
class Pessoa {
    constructor(nome, idade) {
        this.nome = nome;
        this.idade = idade;
    }

    apresentar() {
        console.log("Olá, meu nome é " + this.nome);
    }
}

let pessoa1 = new Pessoa("Carlos", 25);

pessoa1.apresentar();
```

---

## Atributos e Métodos

- **Atributos** → características do objeto.
- **Métodos** → ações do objeto.

---

# Exercícios Resolvidos — POO

---

## Exercício 1 — Classe Carro

```javascript
class Carro {
    constructor(marca, modelo) {
        this.marca = marca;
        this.modelo = modelo;
    }

    exibir() {
        console.log(this.marca + " - " + this.modelo);
    }
}

let carro1 = new Carro("Toyota", "Corolla");

carro1.exibir();
```

---

## Exercício 2 — Classe Aluno

```javascript
class Aluno {
    constructor(nome, nota) {
        this.nome = nome;
        this.nota = nota;
    }

    verificar() {
        if (this.nota >= 7) {
            console.log("Aprovado");
        } else {
            console.log("Reprovado");
        }
    }
}

let aluno1 = new Aluno("Ana", 8);

aluno1.verificar();
```

---

## Exercício 3 — Classe ContaBancaria

```javascript
class ContaBancaria {
    constructor(saldo) {
        this.saldo = saldo;
    }

    depositar(valor) {
        this.saldo += valor;
    }

    sacar(valor) {
        this.saldo -= valor;
    }
}

let conta = new ContaBancaria(1000);

conta.depositar(500);
conta.sacar(200);

console.log(conta.saldo);
```

---

# Resumo Geral

| Tema | Conceito |
|---|---|
| Variáveis | Armazenam dados |
| Matemática | Operações numéricas |
| Decisão | Escolhas no código |
| Repetição | Loops |
| Funções | Reutilização de código |
| POO | Organização com objetos |

---

# Sugestões de Prática

1. Faça calculadora simples.
2. Crie sistema de notas.
3. Desenvolva tabuada automática.
4. Crie cadastro de alunos usando classes.
5. Faça jogo de adivinhação com loops e decisões.

