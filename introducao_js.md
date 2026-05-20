![imagem](prof-saulo-santos-introducao-js.png)

# Introdução ao JavaScript: Fundamentos

Este material apresenta os conceitos básicos da linguagem JavaScript, servindo como uma revisão ou um guia inicial para quem está começando na programação. 

O JavaScript é uma linguagem de programação versátil, sendo a principal linguagem para o desenvolvimento web (junto com HTML e CSS) e também muito utilizada no backend através do Node.js.

Para testar os códigos abaixo, você pode usar o console do seu navegador (F12 > Aba Console) ou o terminal do seu computador (se tiver o Node.js instalado, salvando o código em um arquivo `.js` e rodando `node nome_do_arquivo.js`).

---

## 1. Introdução

O comando mais básico e importante para quem está aprendendo ou depurando código é o `console.log`. Ele exibe uma mensagem ou o valor de uma variável no terminal/console.

```javascript
// Comentário de uma linha
/* 
   Comentário de
   múltiplas linhas
*/
console.log("Olá, mundo!");
```

---

## 2. Variáveis: Tipos e Declaração

Variáveis são espaços na memória do computador para armazenar dados. No JavaScript moderno, utilizamos principalmente `let` e `const` para declarar variáveis. Evitamos usar `var` devido a problemas relacionados ao escopo em projetos maiores.

* **`let`**: Permite que o valor da variável seja alterado posteriormente.
* **`const`**: O valor é constante e não pode ser reatribuído após a declaração inicial.

### Declarando variáveis
```javascript
let nome = "Maria";      // String (Texto)
const idade = 25;        // Number (Número Inteiro)
let preco = 19.99;       // Number (Número Decimal)
let estaEstudando = true;// Boolean (Verdadeiro ou Falso)

console.log(nome, idade, estaEstudando);

nome = "Maria Clara"; // Válido (let permite alterar o valor)
// idade = 26;        // Erro! Não podemos reatribuir um valor a uma constante
```

---

## 3. Funções Matemáticas Embutidas (Operadores)

O JavaScript possui operadores aritméticos nativos ("built-in") para realizar cálculos básicos diretamente.

```javascript
let a = 10;
let b = 3;

console.log("Soma: ", a + b);           // 13
console.log("Subtração: ", a - b);      // 7
console.log("Multiplicação: ", a * b);  // 30
console.log("Divisão: ", a / b);        // 3.3333333333333335
console.log("Resto (Módulo): ", a % b); // 1 (resto da divisão de 10 por 3)
console.log("Potência: ", a ** b);      // 1000 (10 elevado a 3)

// Incremento e Decremento (muito usados em laços de repetição)
let contador = 0;
contador++; // soma 1 (contador agora é 1)
contador--; // subtrai 1 (contador agora é 0)
```

---

## 4. O Objeto Global "Math"

Para cálculos matemáticos mais avançados, o JavaScript oferece o objeto global `Math`. Ele contém propriedades e métodos estáticos prontos para uso.

```javascript
let numeroDecimal = 4.6;

// Arredondamento
console.log(Math.round(numeroDecimal)); // 5 (arredonda para o mais próximo)
console.log(Math.ceil(numeroDecimal));  // 5 (arredonda forçadamente para cima)
console.log(Math.floor(numeroDecimal)); // 4 (arredonda forçadamente para baixo)

// Máximo e Mínimo
console.log(Math.max(10, 50, 30)); // 50 (retorna o maior valor da lista)
console.log(Math.min(10, 50, 30)); // 10 (retorna o menor valor da lista)

// Gerando números aleatórios
// Math.random() gera um número decimal aleatório entre 0 (inclusivo) e 1 (exclusivo)
console.log("Número aleatório (0 a 1):", Math.random()); 

// Gerando um número inteiro aleatório entre 0 e 10
let aleatorio = Math.floor(Math.random() * 11);
console.log("Número aleatório (0 a 10):", aleatorio);

// Constantes matemáticas
console.log("Valor de PI:", Math.PI); // 3.141592653589793
```

---

## 5. Estruturas de Decisão e Operadores Lógicos

As estruturas de decisão permitem que o programa tome caminhos diferentes (execute blocos de código diferentes) dependendo de certas condições.

### Operadores de Comparação
* `==` (Igualdade de valor, mas não verifica o tipo. Ex: `5 == "5"` é verdadeiro)
* `===` (Igualdade estrita: mesmo valor E mesmo tipo, **fortemente recomendado**)
* `!=` (Diferente de valor)
* `!==` (Diferença estrita)
* `>`, `<`, `>=`, `<=`

### Operadores Lógicos
* `&&` (E lógico: **todas** as condições devem ser verdadeiras)
* `||` (OU lógico: **pelo menos uma** condição deve ser verdadeira)
* `!` (NÃO lógico: inverte o valor booleano)

### if / else if / else
```javascript
let nota = 8.5;
let frequencia = 80;

// O aluno precisa ter nota >= 7 E frequência >= 75
if (nota >= 7 && frequencia >= 75) {
    console.log("Situação: Aluno Aprovado!");
} else if (nota >= 5 && frequencia >= 75) {
    console.log("Situação: Aluno em Recuperação.");
} else {
    console.log("Situação: Aluno Reprovado.");
}
```

### Switch
Ideal para múltiplas verificações de igualdade exata em uma mesma variável.
```javascript
let diaSemana = 3;

switch (diaSemana) {
    case 1: 
        console.log("Domingo"); 
        break;
    case 2: 
        console.log("Segunda-feira"); 
        break;
    case 3: 
        console.log("Terça-feira"); 
        break;
    default: 
        console.log("Outro dia");
}
```

### Operador Ternário (If simplificado)
Muito usado para atribuições curtas baseadas em uma condição.
```javascript
let idadePessoa = 18;
// Sintaxe: condicao ? o_que_fazer_se_verdadeiro : o_que_fazer_se_falso
let status = (idadePessoa >= 18) ? "Maior de idade" : "Menor de idade";
console.log(status); // "Maior de idade"
```

---

## 6. Estruturas de Repetição (Loops)

Servem para executar o mesmo bloco de código diversas vezes automaticamente.

### FOR
O mais utilizado quando sabemos a quantidade exata de repetições que desejamos.
```javascript
// Estrutura: (inicialização; condição_de_parada; incremento)
for (let i = 1; i <= 5; i++) {
    console.log("Contagem FOR:", i);
}
```

### WHILE
Utilizado quando não sabemos de antemão quantas repetições ocorrerão; o loop continuará rodando enquanto a condição for verdadeira.
```javascript
let tentativas = 0;

while (tentativas < 3) {
    console.log("Tentativa WHILE número:", tentativas);
    tentativas++; // Muito importante para não causar um "loop infinito"!
}
```

---

## 7. Arrays (Unidimensionais e Multidimensionais)

Um `Array` (também chamado de vetor ou lista) é uma estrutura de dados que armazena múltiplos valores em uma única variável. **Atenção:** No JavaScript, o primeiro elemento sempre está no índice `0`.

### Array Unidimensional
É uma lista simples de elementos.
```javascript
let frutas = ["Maçã", "Banana", "Laranja"];

console.log(frutas[0]); // Acessa o primeiro item: "Maçã"
console.log("Tamanho do array:", frutas.length); // 3

// Adicionando e removendo elementos
frutas.push("Uva");    // Adiciona "Uva" ao final do array
frutas.pop();          // Remove o último elemento ("Uva")
frutas.unshift("Kiwi");// Adiciona "Kiwi" ao início do array
frutas.shift();        // Remove o primeiro elemento ("Kiwi")

// Percorrendo um array (forma moderna)
for (let fruta of frutas) {
    console.log("Temos a fruta:", fruta);
}
```

### Array Multidimensional (Matriz)
É um array que contém outros arrays dentro dele. É muito usado para representar tabelas, grades (grids) ou tabuleiros de jogos.

```javascript
// Matriz 3x3 (ex: estrutura de um jogo da velha ou uma tabela de planilhas)
let matriz = [
    [1, 2, 3], // Linha 0
    [4, 5, 6], // Linha 1
    [7, 8, 9]  // Linha 2
];

// Acessando valores: matriz[linha][coluna]
console.log(matriz[0][1]); // Acessa a linha 0, coluna 1. Resultado: 2
console.log(matriz[2][2]); // Acessa a linha 2, coluna 2. Resultado: 9

// Percorrendo toda a matriz usando dois FORs aninhados
for (let linha = 0; linha < matriz.length; linha++) {
    for (let coluna = 0; coluna < matriz[linha].length; coluna++) {
        console.log(`Posição [${linha}][${coluna}] = ${matriz[linha][coluna]}`);
    }
}
```

---

## 8. JSON (JavaScript Object Notation)

**JSON** é um formato de texto leve e padronizado usado para armazenar e transferir dados. É a forma mais comum de trocar informações entre um site (Frontend) e um servidor (Backend) através de APIs.

Embora sua sintaxe seja derivada dos objetos do JavaScript, **o JSON é, na verdade, uma String (texto puro)**. O formato exige o uso de aspas duplas `" "` ao redor dos nomes das propriedades.

No JavaScript, usamos objetos literais o tempo todo, e a linguagem possui ferramentas nativas para converter entre Objetos JS reais e Strings JSON.

### Objeto JavaScript
```javascript
// Isso é um Objeto JS vivo na memória
const usuarioJS = {
    id: 101,
    nome: "João Silva",
    ativo: true,
    habilidades: ["JavaScript", "HTML"]
};

console.log(usuarioJS.nome); // Acessa o valor da propriedade
```

### 1. Convertendo Objeto JS para String JSON (`JSON.stringify`)
Se quisermos enviar esse usuário para um servidor (salvar no banco de dados), precisamos convertê-lo em texto.

```javascript
// Transforma o objeto JavaScript em uma String formato JSON
let jsonString = JSON.stringify(usuarioJS);

console.log(jsonString);
// Saída no console (repare no formato textual):
// {"id":101,"nome":"João Silva","ativo":true,"habilidades":["JavaScript","HTML"]}

console.log(typeof jsonString); // O tipo de dado agora é "string"
```

### 2. Convertendo String JSON para Objeto JS (`JSON.parse`)
Quando fazemos uma requisição para a internet e recebemos dados (ex: uma previsão do tempo ou dados de um perfil), eles vêm no formato de texto JSON. Para trabalhar com esses dados no código, precisamos "parsear" (converter) de volta para um objeto.

```javascript
// Simulando uma string recebida de uma API da internet
let dadosRecebidosAPI = '{"produto": "Notebook", "preco": 3500, "emEstoque": true}';

// Converte a string JSON para um Objeto JavaScript real
let objetoProduto = JSON.parse(dadosRecebidosAPI);

// Agora podemos acessar as propriedades normalmente
console.log("Produto recebido:", objetoProduto.produto); // "Notebook"
console.log("Preço: R$", objetoProduto.preco);           // 3500
```
