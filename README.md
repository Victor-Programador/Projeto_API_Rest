# 🚀 API REST de Produtos

## 📌 Descrição
Esta é uma API REST simples desenvolvida com Node.js e Express durante meus estudos, com o objetivo de praticar conceitos fundamentais de back-end como rotas, métodos HTTP e estrutura de APIs.

A aplicação permite realizar operações básicas de CRUD (Create, Read, Update, Delete) em produtos.

---

## 🛠️ Tecnologias utilizadas

- Node.js
- Express
- Nodemon

---

## 📂 Funcionalidades

- 📥 Listar todos os produtos  
  `GET /produtos`

- 🔍 Buscar produto por ID  
  `GET /produtos/:id`

- ➕ Criar um novo produto  
  `POST /produtos`

- ✏️ Atualizar um produto  
  `PUT /produtos/:id`

- ❌ Deletar um produto  
  `DELETE /produtos/:id`

---

## ▶️ Como rodar o projeto

### 1. Clone o repositório
 bash
`git clone https://github.com/Victor-Programador/Projeto_API_Rest.git`

### 2. Acesse a pasta do projeto
 bash
 `cd Projeto_API_Rest`

### 3. Instale as dependências
  bash
  `npm install`

### 4. Execute a aplicação
   bash
   `npm run dev`

🌐 A aplicação estará rodando em:
   `http://localhost:3030`

🧪 Como testar a API

Você pode utilizar ferramentas como:

Postman
Insomnia
Exemplo de requisição (POST):

`{
  "nome": "Produto exemplo",
  "preco": 100
}`

⚠️ Observações

Este projeto utiliza armazenamento em memória (sem banco de dados)
Os dados são perdidos ao reiniciar o servidor
Projeto desenvolvido para fins de estudo


👨‍💻 Autor

Desenvolvido por Victor Hugo Rocha Santos
