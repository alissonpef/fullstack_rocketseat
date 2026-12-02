<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Status][status-shield]][repo-url]
[![Plataforma][platform-shield]][repo-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>Fullstack Node.js &amp; React — Rocketseat</h1>

  <p>
    <strong>Repositório de estudos da formação Fullstack da Rocketseat, cobrindo APIs em Node.js/TypeScript, bancos SQL, Docker, testes e React.</strong>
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

Este repositório consolida os 14 módulos práticos da trilha Fullstack da **Rocketseat**. A jornada começa na construção de APIs REST do zero com Node.js e TypeScript, passa por SQL puro, Query Builders (Knex), containerização com Docker, Prisma ORM, autenticação JWT e testes automatizados com Jest, e segue no frontend com React, React Router, React Hook Form, Tailwind CSS e deploy.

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

Mapeamento das pastas do repositório para consulta rápida:

| Pasta / Módulo | Conteúdo / Projeto Prático | Conceitos Abordados |
| :--- | :--- | :--- |
| `01_api` e `02_api_rest` | Fundamentos HTTP e API REST | Rotas, middlewares, parâmetros, JSON e TypeScript |
| `03_database` e `04_query_builder` | Consultas SQL e Knex.js | DDL/DML, migrations e query builder tipado |
| `05_docker` | Containerização de serviços | `Dockerfile`, `docker-compose.yml` e `.dockerignore` |
| `06_orm` | Persistência com Prisma ORM | Schema, migrations e coleção Insomnia |
| `07_auth` e `08_tests` | Segurança e qualidade | Autenticação JWT, autorização e testes unitários/integração com Jest |
| `09_react` e `10_react_router` | Interface web com React + Vite | Componentes, hooks, estado e roteamento |
| `11_react_forms` e `12_tailwind_css` | Formulários e estilização | Validação de formulários e utility-first CSS |
| `13_requisicao_http` e `14_deploy` | Integração e publicação | Consumo de APIs REST e preparação para deploy |

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

## Execução Local

### Pré-requisitos

- Node.js 20+ e `npm`
- Docker e Docker Compose (para `05_docker` e bancos locais)

### Instalação

```bash
git clone https://github.com/alissonpef/fullstack_rocketseat.git
cd fullstack_rocketseat

# Acesse o módulo desejado (cada pasta possui seu próprio package.json)
cd 06_orm

# Instale as dependências e execute conforme o script do módulo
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
