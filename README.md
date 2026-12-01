# Acme Dashboard

Aplicação de demonstração para acompanhar receitas, clientes e faturas. O projeto usa o App Router do Next.js e integra autenticação por credenciais com um banco de dados PostgreSQL.

## Funcionalidades

- Visão geral com indicadores financeiros, gráfico de receitas e faturas recentes.
- Listagem de faturas com pesquisa e paginação.
- Criação, edição e exclusão de faturas.
- Listagem de clientes e respectivos totais de faturas pagas e pendentes.
- Login por e-mail e senha, com rotas do dashboard protegidas.
- Validação de formulários com Zod.

## Tecnologias

- Next.js com App Router e React
- TypeScript
- NextAuth.js com Credentials Provider
- PostgreSQL (`postgres`)
- Tailwind CSS
- Zod
- ESLint com `eslint-config-next/core-web-vitals`

## Requisitos

- Node.js 20.9 ou superior
- pnpm 9 ou superior
- Banco de dados PostgreSQL acessível pela aplicação

## Configuração local

1. Instale as dependências:

   ```bash
   pnpm install
   ```

2. Crie um arquivo `.env.local` na raiz do projeto:

   ```env
   POSTGRES_URL=postgresql://usuario:senha@host:5432/banco
   AUTH_SECRET=gere-um-segredo-forte
   ```

   `POSTGRES_URL` deve apontar para o banco PostgreSQL. A conexão é configurada para exigir SSL. Gere um valor exclusivo para `AUTH_SECRET`, por exemplo:

   ```bash
   openssl rand -base64 32
   ```

   Não compartilhe nem versione arquivos de ambiente ou credenciais.

3. Prepare o banco de dados antes de iniciar a aplicação. O repositório não inclui migrações nem um comando de seed. As consultas esperam estas tabelas:

   - `users`: `id`, `name`, `email` e `password` (hash compatível com bcrypt).
   - `customers`: `id`, `name`, `email` e `image_url`.
   - `invoices`: `id`, `customer_id`, `amount`, `status` e `date`. `amount` é armazenado em centavos e `status` aceita `pending` ou `paid`.
   - `revenue`: `month` e `revenue`.

   A autenticação compara a senha enviada com o hash bcrypt armazenado em `users.password`. Cadastre pelo menos um usuário e os dados relacionados de acordo com o esquema esperado pela aplicação.

## Comandos

| Comando | Descrição |
| --- | --- |
| `pnpm dev` | Inicia o servidor de desenvolvimento com Turbopack. |
| `pnpm lint` | Executa o ESLint no projeto. |
| `pnpm build` | Gera a build de produção. |
| `pnpm start` | Inicia a aplicação em produção após a build. |

Após iniciar o modo de desenvolvimento, acesse [http://localhost:3000](http://localhost:3000).

## Rotas principais

| Rota | Descrição |
| --- | --- |
| `/` | Página inicial. |
| `/login` | Formulário de autenticação. |
| `/dashboard` | Visão geral do dashboard. |
| `/dashboard/invoices` | Pesquisa e listagem de faturas. |
| `/dashboard/invoices/create` | Criação de fatura. |
| `/dashboard/invoices/[id]/edit` | Edição de fatura. |
| `/dashboard/customers` | Listagem de clientes. |

## Organização do projeto

```text
app/
  dashboard/       Páginas e layouts do dashboard
  lib/             Acesso a dados, ações, tipos e utilitários
  login/           Página de autenticação
  ui/              Componentes da interface
auth.config.ts     Regras e callbacks de autenticação
auth.ts            NextAuth e validação de credenciais
proxy.ts           Proteção das rotas do dashboard
next.config.ts     Configuração do Next.js e raiz do Turbopack
```

## Observações

- As imagens de clientes são servidas a partir de `public/`.
- A autenticação e as consultas dependem de um PostgreSQL preparado e acessível; sem ele, as páginas que buscam dados não funcionarão corretamente.
