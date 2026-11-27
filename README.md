# Sistema de Acompanhamento de Demandas de Desenvolvimento

**Time 8 — PI-II-TIME-8**

Sistema para acompanhar demandas de desenvolvimento (tarefas, defeitos, melhorias e documentação), com projetos, responsáveis, status, comentários, histórico e dashboard. Desenvolvido para o componente curricular Projeto Integrador II, com base no Documento de Visão fornecido pelos professores orientadores.

## Integrantes

- Arthur de Senna Nardi Cortina
- Gabriel Passarela Silva
- João Victor Nunes Soares
- Kevin Eziquiel Lima
- Murilo Xavier Sarra da Cunha

## Informações do curso

- **Curso:** Engenharia de Software (PUC Campinas)
- **Componente curricular:** Projeto Integrador II
- **Semestre/Ano:** 2º semestre de 2026
- **Professora orientadora:** Renata Antonia Tadeu Arantes

## Estrutura do projeto

```
frontend/    telas do sistema em HTML, CSS e JavaScript
backend/     API (Node.js + TypeScript + Express) e os arquivos de teste de requisições
database/    scripts do Oracle: criação das tabelas, dados de teste e testes de validação
docs/        documentação do grupo (estrutura, padrão visual e convenção de commits)
```

Documentação: [estrutura](docs/estrutura.md) · [padrão visual](docs/design.md) · [convenção de commits](docs/convencao-commits.md)

## Como executar em um ambiente de testes

O sistema tem três partes que precisam estar rodando juntas: o **banco Oracle**, a **API** e as **telas**.

### Pré-requisitos

- **Oracle Database 12c ou superior** (com SQL Developer, ou outro cliente que execute scripts)
- **Node.js** na versão LTS: https://nodejs.org/pt-br/download
- Conferir no terminal:
  ```
  node --version
  npm --version
  ```
- **Visual Studio Code** com a extensão **Live Server** (para abrir as telas)

### Passo 1 — Criar o banco de dados

No SQL Developer, abra e execute **com "Executar Script" (F5)**, nesta ordem, os arquivos da pasta `database/` (em UTF-8):

1. `01_criar_tabelas.sql` — cria as 11 tabelas, as restrições e os índices
2. `02_dados_teste.sql` — carrega os dados de teste (execute **uma única vez**)

Para recomeçar do zero, rode `00_remover_tabelas.sql` antes do `01`. Mais detalhes no [README da pasta database](database/README.md).

### Passo 2 — Configurar o arquivo `.env`

Dentro da pasta `backend/`, copie o arquivo `.env.example` para `.env` e preencha com os dados do seu Oracle:

| Variável | O que é |
|---|---|
| `ORACLE_HOST` | Endereço do Oracle (normalmente `localhost`) |
| `ORACLE_PORT` | Porta do Oracle (normalmente `1521`) |
| `ORACLE_SERVICE` | Nome do serviço (ex.: `XEPDB1`) |
| `ORACLE_USER` | Usuário do banco (o esquema onde os scripts foram executados) |
| `ORACLE_PASSWORD` | Senha desse usuário |
| `PORT` | Porta da API (padrão `3000`) |
| `TOKEN_SECRET` | Chave que assina os tokens de login (qualquer texto longo e difícil de adivinhar) |

O arquivo `.env` **nunca** vai para o GitHub.

### Passo 3 — Rodar a API

```
cd backend
npm install
npm run dev
```

Quando aparecerem as mensagens abaixo, a API está no ar:

```
Conexão com o Oracle estabelecida.
Servidor ativo na porta 3000 -> http://localhost:3000
```

Para parar, use `Ctrl + C`. Outros comandos: `npm run build` (compila para a pasta `dist/`) e `npm start` (executa a versão compilada).

### Passo 4 — Abrir as telas

Com a API rodando, abra `frontend/pages/login.html` com o **Live Server** (botão "Go Live" no VS Code). Não é preciso instalar nada no frontend.

Use um dos usuários de teste para entrar (todos os usuários e perfis estão no [README do backend](backend/README.md)):

| Perfil | E-mail | Senha |
|---|---|---|
| Administrador | arthur@dominio.com | Admin@123 |
| Líder de Projeto | murilo@dominio.com | Lider@123 |
| Membro da Equipe | gabriel@dominio.com | Membro@123 |

## Testar a API diretamente

As requisições prontas estão na pasta `backend/testes/` (formato `.http`, para a extensão REST Client ou para o Thunder Client). Veja o passo a passo no [README do backend](backend/README.md#como-testar).

## Rotas da API

A lista completa de rotas, o formato das respostas, os parâmetros de filtro, os critérios do dashboard e o ciclo de vida do status estão no [README do backend](backend/README.md).