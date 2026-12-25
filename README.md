# Cerimonial Studio

Sistema de gestão para cerimonialistas: cadastro de casais, planner do evento,
checklist, contratos, roteiros, emergências e perfil, com planos gratuito e pagos.

## Stack

- Front: React 19 + Vite + Tailwind CSS 4 (PWA)
- Banco e autenticação: Supabase (schemas SQL na raiz do repo)
- Pagamentos: Stripe (checkout de assinatura + webhook)

## Rodar localmente

Pré-requisitos: Node.js e um projeto Supabase com os schemas aplicados
(`supabase_schema.sql`, `supabase_profile_schema.sql`, `supabase_roteiros_schema.sql`,
`supabase_schema_stripe.sql`).

1. `npm install`
2. Copie `.env.example` para `.env` e preencha Supabase e Stripe
3. `npm run dev` — sobe o Express (`server.ts`, porta 3000) com o Vite embutido

## Deploy — atenção

O deploy atual na Vercel é **só o front estático** (`vite build`). O servidor
Express (`server.ts`) não roda na Vercel: sem ele, `/api/create-checkout` e
`/api/webhooks` não existem em produção e a assinatura paga não fecha.
Para vender de verdade é preciso portar essas rotas para funções serverless
(`api/`) ou hospedar o servidor em outro lugar, e apontar o webhook do Stripe
para a URL final.
