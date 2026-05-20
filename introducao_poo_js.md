![imagem](prof-saulo-santos-introducao-js-poo.png)
# Introdução à Programação Orientada a Objetos (POO) em JavaScript

A Programação Orientada a Objetos (POO) é um paradigma de programação baseado no conceito de "objetos", que podem conter dados (atributos) e códigos (métodos). No JavaScript moderno (ES6+), utilizamos a palavra-chave `class` para facilitar a criação e organização desses objetos.

Neste material, você aprenderá os conceitos básicos de POO com dois tipos de exemplos:
1. **JavaScript Puro (Terminal/Node.js):** Foco total na lógica e na estrutura do código, rodando diretamente no terminal.
2. **Integração Visual (HTML + CSS + JS):** O mesmo conceito aplicado em uma interface gráfica que pode ser aberta no navegador.

---

## 1. O Básico: Classes e Objetos

Uma **Classe** é como uma planta de uma casa (um molde), enquanto o **Objeto** é a casa construída a partir dessa planta.

### 💻 Versão 1: Terminal (Node.js)
Crie um arquivo chamado `pessoa.js`:

```javascript
// pessoa.js

// 1. Definindo a Classe (o molde)
class Pessoa {
    // O construtor é o método chamado quando um novo objeto é criado
    constructor(nome, idade) {
        this.nome = nome;   // Atributo
        this.idade = idade; // Atributo
    }

    // Método (uma ação que o objeto pode fazer)
    apresentar() {
        return `Olá! Meu nome é ${this.nome} e tenho ${this.idade} anos.`;
    }
}

// 2. Criando (Instanciando) um Objeto
const aluno1 = new Pessoa("Carlos", 20);
const aluno2 = new Pessoa("Ana", 22);

// 3. Executando e exibindo no terminal
console.log(aluno1.apresentar());
console.log(aluno2.apresentar());
```
**Como executar:** No terminal, digite `node pessoa.js`.

---

### 🌐 Versão 2: Navegador (HTML + CSS + JS)
Crie um arquivo chamado `pessoa.html`:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>POO - Pessoa</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f4f4f9; padding: 20px; }
        .container { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); max-width: 400px; margin: auto; }
        input, button { width: 100%; padding: 10px; margin: 8px 0; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
        button { background-color: #007bff; color: white; cursor: pointer; border: none; font-weight: bold; }
        button:hover { background-color: #0056b3; }
        .resultado { margin-top: 15px; padding: 10px; background-color: #e9ecef; border-left: 4px solid #007bff; }
    </style>
</head>
<body>

<div class="container">
    <h2>Criar Pessoa</h2>
    <input type="text" id="nome" placeholder="Digite o nome">
    <input type="number" id="idade" placeholder="Digite a idade">
    <button onclick="criarEExibir()">Apresentar</button>

    <div id="resultado" class="resultado" style="display: none;"></div>
</div>

<script>
    class Pessoa {
        constructor(nome, idade) {
            this.nome = nome;
            this.idade = idade;
        }

        apresentar() {
            return `Olá! Meu nome é <strong>${this.nome}</strong> e tenho <strong>${this.idade}</strong> anos.`;
        }
    }

    function criarEExibir() {
        const nome = document.getElementById('nome').value;
        const idade = document.getElementById('idade').value;
        
        if(!nome || !idade) {
            alert("Preencha todos os campos!");
            return;
        }

        const pessoa = new Pessoa(nome, idade);
        
        const divResultado = document.getElementById('resultado');
        divResultado.innerHTML = pessoa.apresentar();
        divResultado.style.display = 'block';
    }
</script>

</body>
</html>
```
**Como executar:** Dê um duplo clique no arquivo `pessoa.html` para abri-lo em seu navegador.

---

## 2. Manipulação de Estado (Atributos) e Métodos

Os objetos mantêm seu próprio estado (valores atuais de seus atributos), que pode ser alterado por seus métodos. A isso damos o nome de encapsulamento e manutenção de estado.

### 💻 Versão 1: Terminal (Node.js)
Crie um arquivo chamado `conta.js`:

```javascript
// conta.js

class ContaBancaria {
    constructor(titular, saldoInicial) {
        this.titular = titular;
        this.saldo = saldoInicial;
    }

    depositar(valor) {
        if (valor > 0) {
            this.saldo += valor;
            return `Depósito de R$${valor} realizado com sucesso.`;
        }
        return "Valor de depósito inválido.";
    }

    sacar(valor) {
        if (valor > 0 && valor <= this.saldo) {
            this.saldo -= valor;
            return `Saque de R$${valor} realizado com sucesso.`;
        }
        return "Saldo insuficiente ou valor inválido.";
    }

    exibirSaldo() {
        return `Saldo atual de ${this.titular}: R$${this.saldo}`;
    }
}

const minhaConta = new ContaBancaria("Saulo", 100);
console.log(minhaConta.exibirSaldo());
console.log(minhaConta.depositar(50));
console.log(minhaConta.sacar(30));
console.log(minhaConta.exibirSaldo());
```

---

### 🌐 Versão 2: Navegador (HTML + CSS + JS)
Crie um arquivo chamado `conta.html`:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>POO - Conta Bancária</title>
    <style>
        body { font-family: 'Arial', sans-serif; background: #e0f7fa; padding: 20px; }
        .banco-card { background: white; padding: 20px; border-radius: 10px; max-width: 350px; margin: 0 auto; box-shadow: 0 5px 15px rgba(0,0,0,0.2); }
        .saldo-display { font-size: 24px; color: #00796b; text-align: center; margin: 20px 0; font-weight: bold; }
        input { width: calc(100% - 22px); padding: 10px; margin-bottom: 10px; border: 1px solid #b2dfdb; border-radius: 5px; }
        .btn-group { display: flex; gap: 10px; }
        button { flex: 1; padding: 10px; border: none; border-radius: 5px; cursor: pointer; font-weight: bold; color: white; }
        .btn-deposito { background-color: #4caf50; }
        .btn-saque { background-color: #f44336; }
        .log { margin-top: 15px; font-size: 14px; color: #555; text-align: center; min-height: 20px;}
    </style>
</head>
<body>

<div class="banco-card">
    <h3 style="text-align: center; margin-top: 0;">Banco JS</h3>
    <div class="saldo-display" id="saldoDisplay">R$ 0.00</div>
    
    <input type="number" id="valorInput" placeholder="Digite o valor">
    
    <div class="btn-group">
        <button class="btn-deposito" onclick="fazerDeposito()">Depositar</button>
        <button class="btn-saque" onclick="fazerSaque()">Sacar</button>
    </div>

    <div class="log" id="mensagemLog">Aguardando operação...</div>
</div>

<script>
    // A Classe encapsula a lógica de negócio
    class ContaBancaria {
        constructor() {
            this.saldo = 0;
        }
        depositar(valor) {
            if (valor > 0) {
                this.saldo += valor;
                return true;
            }
            return false;
        }
        sacar(valor) {
            if (valor > 0 && valor <= this.saldo) {
                this.saldo -= valor;
                return true;
            }
            return false;
        }
    }

    // Instanciando o objeto da conta que será manipulado pela interface
    const contaCorrente = new ContaBancaria();

    // Funções de Interface (Manipulam o DOM e chamam os métodos do objeto)
    function atualizarTela(mensagem) {
        document.getElementById('saldoDisplay').innerText = `R$ ${contaCorrente.saldo.toFixed(2)}`;
        document.getElementById('mensagemLog').innerText = mensagem;
    }

    function fazerDeposito() {
        const valor = Number(document.getElementById('valorInput').value);
        if (contaCorrente.depositar(valor)) {
            atualizarTela(`Sucesso: R$ ${valor} depositados.`);
        } else {
            atualizarTela("Erro: Valor inválido para depósito.");
        }
    }

    function fazerSaque() {
        const valor = Number(document.getElementById('valorInput').value);
        if (contaCorrente.sacar(valor)) {
            atualizarTela(`Sucesso: R$ ${valor} sacados.`);
        } else {
            atualizarTela("Erro: Saldo insuficiente ou valor inválido.");
        }
    }
</script>

</body>
</html>
```

---

## 3. Exercício Prático: Classe Produto

Chegou a sua vez de praticar! O objetivo é criar uma classe `Produto` que tenha:
- **Atributos:** `nome`, `preco`, `quantidadeEstoque`.
- **Métodos:** 
  - `adicionarEstoque(qtd)`
  - `vender(qtd)` (não deve permitir vender se a quantidade solicitada for maior que o estoque)
  - `exibirDetalhes()` (retorna uma string com as informações atuais)

### 💻 Desafio 1: No Terminal (Node.js)
1. Crie o arquivo `produto.js`.
2. Implemente a classe `Produto`.
3. Instancie um produto (ex: Teclado, R$ 150, 10 unidades).
4. Faça algumas vendas e reposições de estoque chamando os métodos.
5. Use `console.log()` para verificar se a lógica funciona e se o estoque é atualizado corretamente.

### 🌐 Desafio 2: No Navegador (HTML + CSS)
1. Crie o arquivo `produto.html`.
2. Monte uma tela (parecida com a do Banco JS) que exiba o nome do produto, preço e quantidade disponível em destaque.
3. Crie botões para "Comprar 1 unidade" e "Repor 5 unidades".
4. Conecte os botões aos métodos do seu objeto JavaScript para atualizar a tela interativamente.

---
### 💡 Dica do Instrutor
> Para dominar POO em JavaScript (e na programação em geral), sempre pense primeiro na **Lógica de Negócio (O Terminal)**. Se a sua classe funciona puramente no console (sem HTML e botões), ela vai funcionar perfeitamente em qualquer interface (Web, Mobile, Desktop). Essa separação entre "Lógica" (A Classe) e "Interface" (O HTML/CSS) é a base fundamental do desenvolvimento de software moderno!
