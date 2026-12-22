# Memoteca

Aplicação web para gerenciamento de memórias e pensamentos, desenvolvida com JavaScript e operações CRUD por meio de requisições HTTP.

## Visão geral

<img src="./assets/imagens/memoteca.png" alt="Captura de tela completa da aplicação Memoteca" width="100%">

## Funcionalidades

- Cadastro de pensamentos.
- Listagem de pensamentos cadastrados.
- Edição de pensamentos existentes.
- Exclusão de pensamentos.
- Exibição de estado vazio quando não existem registros.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- Axios
- JSON Server

## Como executar o projeto

### Pré-requisitos

- [Node.js](https://nodejs.org/)
- npm

### 1. Clone o repositório

```bash
git clone <repository-url>
```

### 2. Acesse a pasta do projeto

```bash
cd memoteca
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Inicie o JSON server

Acesse a pasta `backend`:

```bash
cd backend
```

Execute o comando:

```bash
npm start
```

O JSON Server será iniciado e disponibilizará os dados da aplicação por meio de uma API local.

**Importante:** mantenha o terminal executando o servidor enquanto utiliza a aplicação.

### 5. Execute a aplicação

Abra o arquivo `index.html` no navegador ou utilize uma extensão como Live Server no VS Code.

## Requisições HTTP

A aplicação utiliza Axios para realizar operações CRUD no JSON server:

| Método | Operação | Descrição             |
| ------ | -------- | --------------------- |
| GET    | Read     | Buscar pensamentos    |
| POST   | Create   | Cadastrar pensamentos |
| PUT    | Update   | Atualizar pensamentos |
| DELETE | Delete   | Excluir pensamentos   |

## Objetivo do projeto

Aplicar conhecimentos de JavaScript, manipulação do DOM, modularização, requisições HTTP e integração entre frontend e uma API simulada com JSON Server.
