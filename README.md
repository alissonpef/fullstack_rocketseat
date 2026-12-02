<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Status][status-shield]][repo-url]
[![Plataforma][platform-shield]][platform-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>Formação Full-Stack — Rocketseat</h1>

  <p>
    <strong>Repositório de estudos da formação Full-Stack da <a href="https://www.rocketseat.com.br/">Rocketseat</a>, cobrindo Node.js, TypeScript, SQL, Docker, Prisma ORM, testes e React.</strong>
  </p>

  <p>
    <a href="#sobre-o-curso">Sobre o Curso</a>
    &middot;
    <a href="#construído-com">Tecnologias</a>
    &middot;
    <a href="#módulos-e-conteúdo">Módulos</a>
    &middot;
    <a href="#execução-local">Execução Local</a>
  </p>
</div>

<!-- ÍNDICE -->
<details>
  <summary><strong>Índice de Navegação</strong></summary>
  <ol>
    <li>
      <a href="#sobre-o-curso">Sobre o Curso</a>
      <ul>
        <li><a href="#construído-com">Construído Com</a></li>
      </ul>
    </li>
    <li><a href="#módulos-e-conteúdo">Módulos e Conteúdo</a></li>
    <li>
      <a href="#execução-local">Execução Local</a>
      <ul>
        <li><a href="#pré-requisitos">Pré-requisitos</a></li>
        <li><a href="#instalação">Instalação</a></li>
      </ul>
    </li>
    <li><a href="#contato">Contato</a></li>
  </ol>
</details>

---

## Sobre o Curso

Este repositório consolida os 14 módulos práticos da **Formação Full-Stack** da **[Rocketseat](https://www.rocketseat.com.br/)**. A jornada parte da construção de uma API HTTP em Node.js puro sem frameworks, evolui para Express + TypeScript, modelagem SQL, Knex.js, Docker, Prisma ORM, autenticação JWT com RBAC e testes com Jest, e avança no frontend com React, React Router, React Hook Form, Tailwind CSS (aplicação completa de reembolsos) e deploy.

### Construído Com

- [![TypeScript][typescript-shield]][typescript-url]
- [![Node.js][node-shield]][node-url]
- [![React][react-shield]][react-url]
- [![Prisma][prisma-shield]][prisma-url]
- [![Docker][docker-shield]][docker-url]
- [![Jest][jest-shield]][jest-url]
- [![Tailwind CSS][tailwind-shield]][tailwind-url]

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

## Módulos e Conteúdo

Mapeamento individual dos 14 módulos do repositório:

| Pasta / Módulo | Conteúdo / Projeto Prático | Conceitos Abordados |
| :--- | :--- | :--- |
| `01_api` | Servidor HTTP em Node.js puro (`server.js`) | `jsonbodyhandler`, `routehandler`, `parseroutepath` e persistência em JSON |
| `02_api_rest` | API REST tipada com Express (`products_controller.ts`) | Rotas modulares, `my_middleware`, tratamento centralizado com `AppError` e TypeScript |
| `03_database` | 11 roteiros SQL práticos | DDL (`CREATE`, `ALTER`, `DROP`), DML e relacionamentos 1:1, 1:N e N:M |
| `04_query_builder` | API com Knex.js e SQLite (`database.db`) | Migrations (`create-courses`, `create-course-modules`), seeds e query builder |
| `05_docker` | Containerização de API Node.js | `Dockerfile`, `docker-compose.yml`, `.dockerignore` e build de produção |
| `06_orm` | API de perguntas e usuários com Prisma ORM | `schema.prisma`, 3 migrations, `seed.ts` e coleção `routes-insomnia.json` |
| `07_auth` | Autenticação e autorização | Sessões JWT, `ensureAuthenticated`, `verifyUserAuthorization` (perfis de acesso) |
| `08_tests` | Suíte de testes automatizados | Testes unitários (`sum.test.ts`) e de API (`products.test.ts`) com Jest |
| `09_react` | Fundamentos do React + Vite | Componentes (`button`), CSS Modules e custom hook (`useMessage`) |
| `10_react_router` | Roteamento SPA com React Router | `Layout`, rotas dinâmicas (`Home`, `Products`, `Details`, `NotFound`) |
| `11_react_forms` | Formulários em React | Validação e gerenciamento de estado em formulários |
| `12_tailwind_css` | Interface do sistema **Refund** (Reembolsos) | Layouts (`AuthLayout`, `AppLayout`), rotas por perfil (`EmployeeRoutes`, `ManagerRoutes`) e Tailwind CSS |
| `13_requisicao_http` | **Refund** integrado à API REST | `AuthContext`, `useAuth`, cliente HTTP (`services/api.ts`), upload de comprovantes e paginação |
| `14_deploy` | Jogo de adivinhação de palavras em React | Componentização completa (`Header`, `Letter`, `LettersUsed`, `Tip`) e build para produção |

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

## Execução Local

### Pré-requisitos

- Node.js 20+ e `npm`
- Docker e Docker Compose (para o módulo `05_docker`)

### Instalação

```bash
git clone https://github.com/alissonpef/fullstack_rocketseat.git
cd fullstack_rocketseat

# Acesse o módulo desejado (cada pasta possui seu próprio package.json)
cd 06_orm

# Instale as dependências e rode o projeto
npm install
npm run dev
```

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

## Contato

**Álisson Pereira Ferreira**

- E-mail: [alissonpef@gmail.com](mailto:alissonpef@gmail.com)
- LinkedIn: [linkedin.com/in/alisson-pereira-ferreira](https://www.linkedin.com/in/alisson-pereira-ferreira/)
- GitHub: [@alissonpef](https://github.com/alissonpef)

Repositório: [https://github.com/alissonpef/fullstack_rocketseat](https://github.com/alissonpef/fullstack_rocketseat)

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

Made with ❤️ by **Alisson Pereira**.

<!-- MARKDOWN SHIELDS & URL REFERENCES -->

[status-shield]: https://img.shields.io/badge/Estudos-Concluído-2ea44f?style=for-the-badge
[platform-shield]: https://img.shields.io/badge/Plataforma-Rocketseat-8257E5?style=for-the-badge
[platform-url]: https://www.rocketseat.com.br/
[repo-url]: https://github.com/alissonpef/fullstack_rocketseat
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/alisson-pereira-ferreira/
[typescript-shield]: https://img.shields.io/badge/TypeScript-5+-3178C6?style=for-the-badge&logo=typescript&logoColor=white
[typescript-url]: https://www.typescriptlang.org/
[node-shield]: https://img.shields.io/badge/Node.js-20+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white
[node-url]: https://nodejs.org/
[react-shield]: https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black
[react-url]: https://react.dev/
[prisma-shield]: https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white
[prisma-url]: https://www.prisma.io/
[docker-shield]: https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white
[docker-url]: https://www.docker.com/
[jest-shield]: https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white
[jest-url]: https://jestjs.io/
[tailwind-shield]: https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white
[tailwind-url]: https://tailwindcss.com/
