# 🚗 AutoParts — Loja Virtual de Peças Automotivas

## 📌 Sobre o projeto

O **AutoParts** é um sistema de comércio eletrônico desenvolvido para uma loja de peças automotivas. O projeto permite que clientes naveguem pelo catálogo de produtos, realizem cadastros, efetuem compras e acompanhem seus pedidos.

O sistema também possui um painel administrativo para gerenciamento de produtos e pedidos.

O projeto foi desenvolvido com foco na aplicação prática de conceitos de desenvolvimento web, integração entre front-end e back-end, autenticação de usuários e manipulação de dados.

## 🚀 Funcionalidades

### 👤 Área do cliente
- Cadastro de clientes.
- Login e autenticação.
- Visualização do catálogo de produtos.
- Pesquisa de produtos.
- Visualização dos detalhes dos produtos.
- Adição e remoção de produtos do carrinho.
- Controle de quantidade dos produtos.
- Finalização de compras.
- Seleção da forma de pagamento.
- Consulta do histórico de pedidos.

### 🔐 Painel administrativo
- Acesso restrito a administradores.
- Cadastro de novos produtos.
- Edição de produtos existentes.
- Exclusão de produtos.
- Consulta de todos os pedidos.
- Atualização do status dos pedidos.
- Controle de estoque.

## 🛠️ Tecnologias utilizadas

### Front-end
- HTML5
- CSS3
- JavaScript

### Back-end
- Node.js
- Express
- JSON Web Token (JWT)
- BcryptJS
- CORS

### Armazenamento de dados
- Arquivos JSON.

## 📂 Estrutura do projeto

```text
loja-pecas-automotivas/
│
├── backend/
│   ├── controladores/
│   ├── dados/
│   ├── middlewares/
│   ├── rotas/
│   ├── package.json
│   └── servidor.js
│
├── frontend/
│   ├── css/
│   ├── js/
│   ├── imagens/
│   ├── index.html
│   ├── produtos.html
│   ├── produto.html
│   ├── carrinho.html
│   ├── checkout.html
│   ├── login.html
│   ├── cadastro.html
│   ├── meus-pedidos.html
│   └── admin.html
│
├── .gitignore
└── README.md
```

## ⚙️ Como executar o projeto

### 1. Pré-requisitos

Antes de iniciar, é necessário ter instalado:

- Node.js
- npm

### 2. Clonar o repositório

```bash
git clone https://github.com/kauan212/loja-pecas-automotivas.git
```

### 3. Acessar a pasta do projeto

```bash
cd loja-pecas-automotivas
```

### 4. Instalar as dependências

```bash
cd backend
npm install
```

### 5. Iniciar o servidor

Para desenvolvimento:

```bash
npm run dev
```

Ou para execução normal:

```bash
npm start
```

### 6. Acessar a aplicação

Com o servidor iniciado, abra o navegador e acesse:

http://localhost:3000

## 🔒 Segurança

O projeto utiliza:
- Senhas armazenadas com hash por meio do BcryptJS.
- Autenticação baseada em tokens JWT.
- Controle de acesso para funcionalidades administrativas.
- Validação de dados nas operações principais.

## 📚 Considerações acadêmicas

Este projeto foi desenvolvido como atividade acadêmica, com o objetivo de aplicar conhecimentos de programação, desenvolvimento web, organização de sistemas e manipulação de dados.

A aplicação simula o funcionamento de uma loja virtual de peças automotivas, contemplando operações de clientes e administradores.

## 👨‍💻 Autor

**Kauan de Oliveira Souza**

Projeto acadêmico — Ciência da Computação.