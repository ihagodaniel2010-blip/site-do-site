# Welcome to your Lovable project

## Project info

**URL**: https://lovable.dev/projects/REPLACE_WITH_PROJECT_ID

# Elevate Studio – Next.js + Supabase CMS/Admin

Projeto refatorado para Next.js (App Router) com CMS/Admin real em Supabase.

## Stack

- Next.js 15 + Tailwind
- Supabase (Auth + Postgres + Storage)
- Stripe / Resend / OpenAI / PDF com stubs prontos via API routes

## Setup rápido

1. Copie `.env.example` para `.env.local` e preencha as chaves:

```bash
cp .env.example .env.local
```

2. Execute o schema e seeds no SQL Editor do Supabase:

- `supabase/schema.sql`
- `supabase/seed.sql`

3. Crie buckets no Supabase Storage:

- `portfolio`
- `order-uploads`

4. Rode local:

```bash
npm install
npm run dev
```

## Funcionalidades entregues

- Site público lendo conteúdo do banco (`site_content`) com fallback EN
- Idiomas dinâmicos por `languages.enabled` (sem “coming soon” no front)
- Modal inicial de país + troca de idioma global
- WhatsApp condicional por `pricing_rules.whatsapp_countries`
- Wizard `/start` criando pedido real em `orders` + upload em `uploads`
- Admin protegido via auth + tabela `admin_users`
- Módulos admin: dashboard, content, languages, portfolio, pricing, orders, settings
- API stubs:
	- `POST /api/checkout` (Stripe stub)
	- `POST /api/generate-scope` (OpenAI stub)
	- `POST /api/generate-pdf` (PDF stub)
	- `POST /api/send-pdf` (Resend stub)

## Estrutura principal

- `app/*`: rotas públicas e admin
- `lib/cms.ts`: leitura CMS/pricing/orders
- `lib/supabase/*`: clients (browser/server/service)
- `supabase/schema.sql`: modelo de dados + RLS
- `supabase/seed.sql`: seed EN/PT-BR + dados iniciais

## Observação importante

Para promover um usuário a admin, crie o usuário em Supabase Auth e insira o `auth.users.id` em `admin_users` com role `admin`.

