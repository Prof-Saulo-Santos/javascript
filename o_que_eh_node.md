![imagem](prof-saulo-santos-node.png)

### Principais Características:
* **Backend em JavaScript:** Permite criar servidores web, APIs e sistemas complexos usando exatamente a mesma linguagem utilizada no frontend.
* **Assíncrono e Orientado a Eventos:** O Node.js não bloqueia a execução do código (arquitetura Non-blocking I/O). Ele pode lidar com milhares de conexões simultâneas de forma muito eficiente, sendo ideal para aplicações em tempo real (como chats).
* **NPM (Node Package Manager):** Ao instalar o Node, você ganha acesso ao NPM, o maior ecossistema de bibliotecas de código aberto do mundo, permitindo instalar pacotes prontos para agilizar o desenvolvimento do seu projeto.

---

# Como Instalar o Node.js

Para começar a programar com Node.js no terminal, você precisa instalá-lo no seu computador. Siga o guia abaixo de acordo com o seu Sistema Operacional.

> **Recomendação:** Na página oficial de download, você verá duas versões: **LTS** (Long Term Support - recomendada para a maioria dos usuários por ser a mais estável) e **Current** (versão mais recente com novos recursos, mas que pode conter bugs). Escolha sempre a versão **LTS**.

## 🪟 Windows

A maneira mais simples de instalar no Windows é usando o instalador oficial.

1. Acesse o site oficial: [https://nodejs.org/](https://nodejs.org/)
2. Clique no botão verde correspondente à versão **LTS** (isso fará o download do Instalador do Windows `.msi`).
3. Dê um duplo clique no arquivo baixado para iniciar a instalação.
4. Siga o assistente de instalação clicando em "Next". Aceite os termos de licença.
5. **Muito importante:** Deixe as configurações padrão selecionadas na tela "Custom Setup". Isso garantirá que o Node.js seja adicionado ao "PATH" do seu sistema, o que é necessário para que ele seja reconhecido pelo terminal (Prompt de Comando ou VS Code).
6. Clique em "Install" e aguarde a finalização.

## 🍎 macOS

No macOS, você pode instalar através do site oficial ou usando o gerenciador de pacotes Homebrew.

**Opção 1: Instalador Oficial (Mais fácil)**
1. Acesse [https://nodejs.org/](https://nodejs.org/)
2. Baixe o instalador **LTS** para macOS (arquivo `.pkg`).
3. Abra o arquivo baixado e siga as instruções do assistente na tela até concluir a instalação.

**Opção 2: Usando o Homebrew (Recomendado para desenvolvedores)**
Se você já usa o [Homebrew](https://brew.sh/), abra o terminal e digite:
```bash
brew install node
```

## 🐧 Linux

No Linux, a instalação varia de acordo com a sua distribuição. 

**Usando o Gerenciador de Pacotes (Ubuntu, Debian, Pop!_OS e Mint):**
Abra o terminal e execute os seguintes comandos:
```bash
# Atualiza a lista de pacotes
sudo apt update

# Instala o Node.js e o NPM
sudo apt install nodejs npm
```

**Usando o NVM (Node Version Manager - Recomendado):**
O NVM é uma ferramenta fantástica que permite instalar e alternar entre várias versões do Node.js facilmente, além de evitar problemas de permissão.
1. No terminal, instale o NVM baixando o script oficial:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```
2. Feche e abra o terminal novamente (ou recarregue as configurações com `source ~/.bashrc` ou `source ~/.zshrc`).
3. Instale a versão LTS mais recente do Node.js:
```bash
nvm install --lts
```

---

# Verificando a Instalação

Após concluir a instalação, independentemente do sistema operacional, você deve verificar se tudo deu certo. 

Abra o seu **Terminal** (Prompt de Comando ou PowerShell no Windows, Terminal no Mac/Linux) e digite os dois comandos abaixo:

1. Para verificar a versão do Node.js:
```bash
node -v
```
*(Isso deve retornar a versão instalada, por exemplo: `v20.11.0`)*

2. Para verificar a versão do NPM:
```bash
npm -v
```
*(Isso deve retornar a versão do gerenciador de pacotes, por exemplo: `10.2.4`)*

Se os números de versão aparecerem corretamente, parabéns! O Node.js e o NPM estão instalados e prontos para uso no seu computador. Agora você já pode executar arquivos `.js` diretamente do terminal usando o comando `node nome_do_arquivo.js`.
