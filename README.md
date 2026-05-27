# prd-skill

Skill de PRD (Product Requirements Document) para o Claude Code.

Gera automaticamente PRDs completos e estruturados sempre que detectar intenção de construir uma feature — mesmo sem pedido explícito.

## O que esta skill faz

- **Detecção automática de intenção** — Ativa quando você mencionar: "vou criar uma nova feature", "preciso planejar", "como devo estruturar", "antes de codar", "quero implementar", "nova funcionalidade", etc.
- **Clarificação inteligente** — Faz no máximo 3 perguntas para features ambíguas; pula as perguntas para features óbvias
- **PRD completo em 12 seções** — Contexto, Objetivo, Escopo, Requisitos, Design/UX, Modelagem SQL, RLS, API/Server Actions, Plano de Implementação, Critérios de Aceite, Riscos
- **Qualidade garantida** — Proíbe requisitos vagos, exige Out of Scope, define schema antes de UI, garante deploy incremental
- **Próximos passos automatizados** — Sugere comandos para criar branch, migration, tipos TypeScript e PR draft

## Stack padrão

- **Framework:** Next.js (App Router) + TypeScript
- **Backend:** Supabase (PostgreSQL + RLS + Auth + Realtime)
- **Deploy:** Vercel
- **Package manager:** pnpm
- **CI/CD:** GitHub Actions
- **UI:** Tailwind CSS + shadcn/ui

## Arquivo de referência por tipo de feature

A skill inclui orientações específicas para os tipos mais comuns:

| Tipo | Cobertura |
|------|-----------|
| 🔐 Autenticação | OAuth, magic link, perfis, triggers de signup, proteção de rotas |
| 📋 Listagem / Busca | Paginação, filtros com URL state, índices, full-text search |
| 📝 Formulários / CRUD | Server Actions, validação Zod, upload de arquivo, otimistic UI |
| 📊 Dashboard / Analytics | RPCs, cache com unstable_cache, gráficos, métricas agregadas |
| 🔌 Integração API Externa | Webhooks, HMAC, idempotência, rate limiting |
| ⚡ Realtime | Supabase Realtime, Server + Client Component pattern, cleanup |

## Instalação

```bash
# No Claude Code
/plugin marketplace add brunofp01/prd-skill
/plugin install prd-skill@prd-skill
```
