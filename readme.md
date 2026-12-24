<h1 align="center">🧩 MVC com Node.js e PostgreSQL</h1>

<p align="center">Projeto de aula para praticar a arquitetura MVC: alunos, professores, cursos e usuários.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/EJS-B4CA65?style=flat-square&logo=ejs&logoColor=black" alt="EJS">
  <img src="https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white" alt="Jest">
  <img src="https://img.shields.io/badge/Inteli-2E2640?style=flat-square" alt="Inteli">
</p>

---

## 🧠 O que pratiquei

- **Models** definem a estrutura e o acesso aos dados no banco.
- **Controllers** cuidam da lógica das requisições e usam os models para ler ou alterar dados.
- **Rotas** ligam cada endereço ao controller certo, como `/alunos` ou `/professores`.
- **Views** em EJS mostram os dados em formulários e tabelas HTML.

```mermaid
flowchart LR
    N[Navegador] --> R[Rotas] --> C[Controllers] --> M[Models] --> D[(PostgreSQL)]
    C --> V[Views EJS] --> N
```

## 🔗 Rotas

O projeto tem dois pontos de entrada:

| Arquivo | Rotas | Conteúdo |
|---|---|---|
| `app.js` | `/alunos`, `/professores`, `/cursos` | Cadastros com páginas em EJS |
| `server.js` | `/users`, `/`, `/about` | API de usuários em JSON e páginas de exemplo |

A API de usuários aceita `GET`, `POST`, `PUT` e `DELETE`. Há exemplos prontos em [`rest.http`](rest.http).

## 🚀 Como rodar

Requer Node.js e um banco PostgreSQL com SSL (o Supabase, por exemplo).

```bash
git clone https://github.com/Mirelasbianchi/mvc-mirela-aulas.git
cd mvc-mirela-aulas
npm install
```

Crie um arquivo `.env` na raiz:

```env
DB_HOST=endereco_do_banco
DB_PORT=5432
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
DB_DATABASE=nome_do_banco
PORT=3000
```

```bash
npm run init-db    # cria a tabela users com registros de exemplo
npm start          # server.js: usuários
node app.js        # app.js: alunos, professores e cursos
```

> O `init-db` cria só a tabela `users`. Para usar o `app.js`, crie antes as tabelas `aluno`, `professor` e `curso`.

## 🧪 Testes

```bash
npm test
npm run test:coverage
```

## 📁 Estrutura

```
mvc-mirela-aulas/
├── config/         # conexão com o banco
├── controllers/    # lógica das requisições
├── models/         # acesso aos dados
├── routes/         # rotas
├── services/       # regras de negócio de usuários
├── tests/          # testes com Jest
└── views/          # páginas em EJS
```

---

<p align="center">Feito por <a href="https://github.com/Mirelasbianchi"><b>Mirela Bianchi</b></a> · <a href="https://www.linkedin.com/in/mirela-bianchi-608601254/">LinkedIn</a></p>
