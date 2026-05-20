![imagem](prof-saulo-santos-revisao-js-html-css.jpg)
# Revisão de JavaScript — Versão Interativa com HTML + CSS + JavaScript

Este material permite que o aluno digite valores nos campos e execute exemplos práticos diretamente no navegador.

---

# 1. Declaração de Variáveis

## Exemplo Interativo

```html
<!DOCTYPE html>
<html>
<head>
<style>
body {
    font-family: Arial;
    padding: 20px;
}

input, button {
    padding: 10px;
    margin: 5px;
}

.resultado {
    margin-top: 10px;
    font-weight: bold;
}
</style>
</head>
<body>

<h2>Declaração de Variáveis</h2>

<input type="text" id="nome" placeholder="Digite seu nome">
<input type="number" id="idade" placeholder="Digite sua idade">

<button onclick="mostrarDados()">Mostrar Dados</button>

<div class="resultado" id="resultado"></div>

<script>
function mostrarDados() {
    let nome = document.getElementById("nome").value;
    let idade = document.getElementById("idade").value;

    document.getElementById("resultado").innerHTML =
        `Nome: ${nome} <br> Idade: ${idade}`;
}
</script>

</body>
</html>
```

---

# 2. Funções Matemáticas

## Exemplo 1 — Soma

```html
<!DOCTYPE html>
<html>
<head>
<style>
body {
    font-family: Arial;
}

input, button {
    padding: 10px;
    margin: 5px;
}
</style>
</head>
<body>

<h2>Soma de Dois Números</h2>

<input type="number" id="n1" placeholder="Número 1">
<input type="number" id="n2" placeholder="Número 2">

<button onclick="somar()">Somar</button>

<p id="resultado"></p>

<script>
function somar() {
    let n1 = Number(document.getElementById("n1").value);
    let n2 = Number(document.getElementById("n2").value);

    let soma = n1 + n2;

    document.getElementById("resultado").innerHTML =
        "Resultado: " + soma;
}
</script>

</body>
</html>
```

---

# Exercícios Resolvidos — Funções Matemáticas

---

## Exercício 1 — Média de Notas

```html
<!DOCTYPE html>
<html>
<body>

<h2>Média de Notas</h2>

<input type="number" id="nota1" placeholder="Nota 1">
<input type="number" id="nota2" placeholder="Nota 2">
<input type="number" id="nota3" placeholder="Nota 3">

<button onclick="calcularMedia()">Calcular Média</button>

<p id="media"></p>

<script>
function calcularMedia() {
    let n1 = Number(document.getElementById("nota1").value);
    let n2 = Number(document.getElementById("nota2").value);
    let n3 = Number(document.getElementById("nota3").value);

    let media = (n1 + n2 + n3) / 3;

    document.getElementById("media").innerHTML =
        "Média: " + media;
}
</script>

</body>
</html>
```

---

## Exercício 2 — Área do Retângulo

```html
<!DOCTYPE html>
<html>
<body>

<h2>Área do Retângulo</h2>

<input type="number" id="base" placeholder="Base">
<input type="number" id="altura" placeholder="Altura">

<button onclick="calcularArea()">Calcular Área</button>

<p id="area"></p>

<script>
function calcularArea() {
    let base = Number(document.getElementById("base").value);
    let altura = Number(document.getElementById("altura").value);

    let area = base * altura;

    document.getElementById("area").innerHTML =
        "Área: " + area;
}
</script>

</body>
</html>
```

---

## Exercício 3 — Conversão Celsius → Fahrenheit

```html
<!DOCTYPE html>
<html>
<body>

<h2>Conversor de Temperatura</h2>

<input type="number" id="celsius" placeholder="Temperatura em Celsius">

<button onclick="converter()">Converter</button>

<p id="fahrenheit"></p>

<script>
function converter() {
    let celsius = Number(document.getElementById("celsius").value);

    let fahrenheit = (celsius * 9/5) + 32;

    document.getElementById("fahrenheit").innerHTML =
        "Fahrenheit: " + fahrenheit;
}
</script>

</body>
</html>
```

---

# 3. Estruturas de Decisão

## Exemplo — Aprovação Escolar

```html
<!DOCTYPE html>
<html>
<body>

<h2>Sistema de Aprovação</h2>

<input type="number" id="nota" placeholder="Digite a nota">

<button onclick="verificar()">Verificar</button>

<p id="situacao"></p>

<script>
function verificar() {
    let nota = Number(document.getElementById("nota").value);

    if (nota >= 7) {
        document.getElementById("situacao").innerHTML = "Aprovado";
    } else {
        document.getElementById("situacao").innerHTML = "Reprovado";
    }
}
</script>

</body>
</html>
```

---

# Exercícios Resolvidos — Estruturas de Decisão

---

## Exercício 1 — Número Positivo ou Negativo

```html
<!DOCTYPE html>
<html>
<body>

<h2>Positivo ou Negativo</h2>

<input type="number" id="numero">

<button onclick="verificarNumero()">Verificar</button>

<p id="resultado"></p>

<script>
function verificarNumero() {
    let numero = Number(document.getElementById("numero").value);

    if (numero >= 0) {
        document.getElementById("resultado").innerHTML = "Positivo";
    } else {
        document.getElementById("resultado").innerHTML = "Negativo";
    }
}
</script>

</body>
</html>
```

---

## Exercício 2 — Par ou Ímpar

```html
<!DOCTYPE html>
<html>
<body>

<h2>Par ou Ímpar</h2>

<input type="number" id="valor">

<button onclick="parOuImpar()">Verificar</button>

<p id="saida"></p>

<script>
function parOuImpar() {
    let valor = Number(document.getElementById("valor").value);

    if (valor % 2 === 0) {
        document.getElementById("saida").innerHTML = "Par";
    } else {
        document.getElementById("saida").innerHTML = "Ímpar";
    }
}
</script>

</body>
</html>
```

---

## Exercício 3 — Maior de Idade

```html
<!DOCTYPE html>
<html>
<body>

<h2>Verificar Idade</h2>

<input type="number" id="idade">

<button onclick="verificarIdade()">Verificar</button>

<p id="mensagem"></p>

<script>
function verificarIdade() {
    let idade = Number(document.getElementById("idade").value);

    if (idade >= 18) {
        document.getElementById("mensagem").innerHTML = "Maior de idade";
    } else {
        document.getElementById("mensagem").innerHTML = "Menor de idade";
    }
}
</script>

</body>
</html>
```

---

# 4. Estruturas de Repetição

## Exemplo — Contagem

```html
<!DOCTYPE html>
<html>
<body>

<h2>Contagem</h2>

<button onclick="contar()">Contar</button>

<p id="contador"></p>

<script>
function contar() {
    let texto = "";

    for (let i = 1; i <= 10; i++) {
        texto += i + " ";
    }

    document.getElementById("contador").innerHTML = texto;
}
</script>

</body>
</html>
```

---

# Exercícios Resolvidos — Estruturas de Repetição

---

## Exercício 1 — Tabuada

```html
<!DOCTYPE html>
<html>
<body>

<h2>Tabuada</h2>

<input type="number" id="tabuada">

<button onclick="gerarTabuada()">Gerar</button>

<p id="resultado"></p>

<script>
function gerarTabuada() {
    let numero = Number(document.getElementById("tabuada").value);

    let texto = "";

    for (let i = 1; i <= 10; i++) {
        texto += numero + " x " + i + " = " + (numero * i) + "<br>";
    }

    document.getElementById("resultado").innerHTML = texto;
}
</script>

</body>
</html>
```

---

## Exercício 2 — Soma de 1 até N

```html
<!DOCTYPE html>
<html>
<body>

<h2>Soma de 1 até N</h2>

<input type="number" id="limite">

<button onclick="somar()">Somar</button>

<p id="soma"></p>

<script>
function somar() {
    let limite = Number(document.getElementById("limite").value);

    let soma = 0;

    for (let i = 1; i <= limite; i++) {
        soma += i;
    }

    document.getElementById("soma").innerHTML = "Soma: " + soma;
}
</script>

</body>
</html>
```

---

## Exercício 3 — Números Pares

```html
<!DOCTYPE html>
<html>
<body>

<h2>Números Pares</h2>

<button onclick="mostrarPares()">Mostrar</button>

<p id="pares"></p>

<script>
function mostrarPares() {
    let texto = "";

    for (let i = 0; i <= 20; i += 2) {
        texto += i + " ";
    }

    document.getElementById("pares").innerHTML = texto;
}
</script>

</body>
</html>
```

---

# 5. Funções

## Exemplo — Função de Soma

```html
<!DOCTYPE html>
<html>
<body>

<h2>Função Soma</h2>

<input type="number" id="a">
<input type="number" id="b">

<button onclick="executar()">Somar</button>

<p id="resultado"></p>

<script>
function soma(a, b) {
    return a + b;
}

function executar() {
    let a = Number(document.getElementById("a").value);
    let b = Number(document.getElementById("b").value);

    document.getElementById("resultado").innerHTML = soma(a, b);
}
</script>

</body>
</html>
```

---

# Exercícios Resolvidos — Funções

---

## Exercício 1 — Dobro

```html
<!DOCTYPE html>
<html>
<body>

<h2>Dobro</h2>

<input type="number" id="numero">

<button onclick="dobro()">Calcular</button>

<p id="resultado"></p>

<script>
function calcularDobro(numero) {
    return numero * 2;
}

function dobro() {
    let numero = Number(document.getElementById("numero").value);

    document.getElementById("resultado").innerHTML =
        calcularDobro(numero);
}
</script>

</body>
</html>
```

---

## Exercício 2 — Maior Número

```html
<!DOCTYPE html>
<html>
<body>

<h2>Maior Número</h2>

<input type="number" id="n1">
<input type="number" id="n2">

<button onclick="comparar()">Comparar</button>

<p id="saida"></p>

<script>
function maior(a, b) {
    if (a > b) {
        return a;
    }

    return b;
}

function comparar() {
    let n1 = Number(document.getElementById("n1").value);
    let n2 = Number(document.getElementById("n2").value);

    document.getElementById("saida").innerHTML =
        "Maior: " + maior(n1, n2);
}
</script>

</body>
</html>
```

---

## Exercício 3 — Saudação

```html
<!DOCTYPE html>
<html>
<body>

<h2>Saudação</h2>

<input type="text" id="nome">

<button onclick="saudar()">Saudar</button>

<p id="mensagem"></p>

<script>
function mensagem(nome) {
    return "Olá, " + nome;
}

function saudar() {
    let nome = document.getElementById("nome").value;

    document.getElementById("mensagem").innerHTML =
        mensagem(nome);
}
</script>

</body>
</html>
```

---

# 6. Programação Orientada a Objetos (POO)

## Exemplo — Classe Pessoa

```html
<!DOCTYPE html>
<html>
<body>

<h2>Classe Pessoa</h2>

<input type="text" id="nome">
<input type="number" id="idade">

<button onclick="criarPessoa()">Criar Pessoa</button>

<p id="resultado"></p>

<script>
class Pessoa {
    constructor(nome, idade) {
        this.nome = nome;
        this.idade = idade;
    }

    apresentar() {
        return `Olá, meu nome é ${this.nome} e tenho ${this.idade} anos.`;
    }
}

function criarPessoa() {
    let nome = document.getElementById("nome").value;
    let idade = document.getElementById("idade").value;

    let pessoa = new Pessoa(nome, idade);

    document.getElementById("resultado").innerHTML =
        pessoa.apresentar();
}
</script>

</body>
</html>
```

---

# Exercícios Resolvidos — POO

---

## Exercício 1 — Classe Carro

```html
<!DOCTYPE html>
<html>
<body>

<h2>Classe Carro</h2>

<input type="text" id="marca" placeholder="Marca">
<input type="text" id="modelo" placeholder="Modelo">

<button onclick="criarCarro()">Criar</button>

<p id="resultado"></p>

<script>
class Carro {
    constructor(marca, modelo) {
        this.marca = marca;
        this.modelo = modelo;
    }

    exibir() {
        return this.marca + " - " + this.modelo;
    }
}

function criarCarro() {
    let marca = document.getElementById("marca").value;
    let modelo = document.getElementById("modelo").value;

    let carro = new Carro(marca, modelo);

    document.getElementById("resultado").innerHTML = carro.exibir();
}
</script>

</body>
</html>
```

---

## Exercício 2 — Classe Aluno

```html
<!DOCTYPE html>
<html>
<body>

<h2>Classe Aluno</h2>

<input type="text" id="nome">
<input type="number" id="nota">

<button onclick="verificarAluno()">Verificar</button>

<p id="resultado"></p>

<script>
class Aluno {
    constructor(nome, nota) {
        this.nome = nome;
        this.nota = nota;
    }

    situacao() {
        if (this.nota >= 7) {
            return "Aprovado";
        }

        return "Reprovado";
    }
}

function verificarAluno() {
    let nome = document.getElementById("nome").value;
    let nota = Number(document.getElementById("nota").value);

    let aluno = new Aluno(nome, nota);

    document.getElementById("resultado").innerHTML =
        aluno.situacao();
}
</script>

</body>
</html>
```

---

## Exercício 3 — Conta Bancária

```html
<!DOCTYPE html>
<html>
<body>

<h2>Conta Bancária</h2>

<input type="number" id="saldo" placeholder="Saldo inicial">
<input type="number" id="deposito" placeholder="Valor depósito">

<button onclick="operacao()">Executar</button>

<p id="resultado"></p>

<script>
class Conta {
    constructor(saldo) {
        this.saldo = saldo;
    }

    depositar(valor) {
        this.saldo += valor;
    }
}

function operacao() {
    let saldo = Number(document.getElementById("saldo").value);
    let deposito = Number(document.getElementById("deposito").value);

    let conta = new Conta(saldo);

    conta.depositar(deposito);

    document.getElementById("resultado").innerHTML =
        "Saldo final: " + conta.saldo;
}
</script>

</body>
</html>
```

---

# Sugestões de Uso em Sala

1. Salve cada exemplo como `.html`.
2. Abra no navegador.
3. Digite valores nos campos.
4. Execute os botões.
5. Observe o comportamento do JavaScript em tempo real.

---

# Desafios Extras

1. Adicionar cores com CSS.
2. Criar validações de formulário.
3. Melhorar o layout com Flexbox.
4. Adicionar mensagens de erro.
5. Criar mini sistemas completos usando HTML + CSS + JavaScript.

