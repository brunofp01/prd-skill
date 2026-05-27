---
name: prd
description: PRD (Product Requirements Document). Ativar SEMPRE que o usuário mencionar intenção de construir algo — "vou criar uma nova feature", "preciso planejar", "como devo estruturar", "antes de codar", "revisão de design", "quero implementar", "nova funcionalidade", "quero construir", "vou desenvolver", "como implementar", "quero adicionar", "preciso de uma tela". Se há intenção de construir, esta skill age automaticamente mesmo sem pedido explícito de PRD.
license: MIT
---

# PRD Skill — Product Requirements Document

## Stack de Referência (sempre considerado por padrão)

| Camada | Tecnologia |
|--------|-----------|
| Framework | Next.js (App Router) + TypeScript |
| Backend | Supabase (PostgreSQL + RLS + Auth + Realtime) |
| Deploy | Vercel |
| Package manager | pnpm |
| CI/CD | GitHub Actions |
| UI | Tailwind CSS + shadcn/ui |
| Forms | React Hook Form + Zod |

---

## Como Agir ao Detectar Intenção de Feature

### Passo 1 — Avaliar complexidade

**Feature simples e óbvia** (ex: "adicionar campo de telefone", "botão de exportar CSV") → Pular perguntas e gerar PRD diretamente.

**Feature com ambiguidades críticas** → Fazer **no máximo 3 perguntas** antes de gerar. Escolher apenas as mais relevantes entre:

1. **Quem usa?** — Qual perfil acessa? (admin, usuário autenticado, visitante público, todos?)
2. **Critério de sucesso?** — Como saberemos que funcionou? (métrica, comportamento esperado)
3. **Restrições?** — Limitações técnicas, de prazo, de escopo ou integrações existentes?

### Passo 2 — Gerar o PRD completo

Todos os 12 blocos abaixo são obrigatórios. Nenhum pode ser omitido.

---

## Template PRD — Preencher Sempre

```
# PRD: [Nome da Feature]

**Data:** [data atual]
**Status:** Draft
**Stack:** Next.js + TypeScript + Supabase + Vercel + pnpm

---

## 1. Contexto e Problema

[2-4 parágrafos descrevendo a situação atual, a dor ou oportunidade.
Responder: por que isso precisa existir agora? Qual o custo de NÃO fazer?]

---

## 2. Objetivo

> Permitir que **[persona específica]** consiga **[ação específica e mensurável]**
> para que **[benefício concreto para o negócio ou usuário]**.

---

## 3. Escopo

### ✅ In Scope

- [Item 1 — o que será construído]
- [Item 2 — limitar ao mínimo necessário para atingir o objetivo]

### ❌ Out of Scope

- [Item 1 — o que explicitamente NÃO será feito nesta versão]
- [Item 2 — extensões naturais deixadas para versões futuras]
- [Item 3 — integrações ou casos de uso que parecem relacionados mas não são]

> ⚠️ Out of Scope é OBRIGATÓRIO em todo PRD. Mínimo de 2 itens sempre.

---

## 4. Requisitos Funcionais

> Formato obrigatório: "O sistema deve [verbo] [complemento]"
> INVÁLIDO: "deve ser fácil de usar", "deve funcionar bem"
> VÁLIDO: "O sistema deve exibir erro em menos de 200ms após submit inválido"

| # | Requisito | Prioridade |
|---|-----------|-----------|
| RF-01 | O sistema deve [verbo + complemento específico e verificável] | Must Have |
| RF-02 | O sistema deve [verbo + complemento específico e verificável] | Must Have |
| RF-03 | O sistema deve [verbo + complemento específico e verificável] | Should Have |
| RF-04 | O sistema deve [verbo + complemento específico e verificável] | Could Have |

**Prioridades:** Must Have (bloqueante para o lançamento) · Should Have (importante mas não bloqueia) · Could Have (desejável se houver tempo)

---

## 5. Requisitos Não-Funcionais

| Categoria | Requisito | Métrica Concreta |
|-----------|-----------|-----------------|
| Performance | Tempo de resposta da API | < 500ms no P95 |
| Performance | LCP (Largest Contentful Paint) | < 2.5s (Core Web Vitals) |
| Performance | CLS (Cumulative Layout Shift) | < 0.1 |
| Segurança | Autenticação | Todas as rotas protegidas via middleware |
| Segurança | Autorização | RLS habilitado em todas as tabelas novas |
| Segurança | Validação | Inputs validados com Zod antes de persistir |
| Acessibilidade | Padrão WCAG | 2.1 Nível AA |
| Disponibilidade | Uptime | 99.9% (Vercel SLA + Supabase SLA) |
| [Específico] | [Requisito da feature] | [Número ou condição verificável] |

---

## 6. Design e UX

### Fluxo Principal

```
[Ponto de entrada] → [Ação do usuário] → [Feedback imediato] → [Resultado/Estado final]
```

### Estados da UI — TODOS obrigatórios

| Estado | Descrição | Implementação |
|--------|-----------|---------------|
| **Loading** | Dados sendo carregados | Skeleton loader (não spinner isolado) |
| **Vazio** | Nenhum dado disponível | Ilustração + mensagem clara + CTA primário |
| **Erro** | Falha na operação | Toast + mensagem legível + botão "Tentar novamente" |
| **Sucesso** | Operação concluída | Toast de sucesso + atualização otimista da UI |
| **Parcial** | Dados carregados parcialmente | Mostrar o que há + indicador de carregamento restante |
| **Mobile** | Viewport < 768px | [Descrever adaptações específicas: stack vertical, gestos, etc.] |

### Componentes Necessários

- [ ] [Componente 1] — [propósito e comportamento esperado]
- [ ] [Componente 2] — [propósito e comportamento esperado]
- [ ] [Componente 3] — [propósito e comportamento esperado]

---

## 7. Modelagem de Dados

> ⚠️ **REGRA INVIOLÁVEL: modelagem de dados ANTES dos componentes.**
> O schema é a fonte de verdade. UI é derivada dos dados, nunca o contrário.

```sql
-- =============================================
-- TABELA PRINCIPAL
-- =============================================
CREATE TABLE public.[nome_tabela] (
  id          uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id     uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  -- Colunas da feature
  [coluna_1]  [tipo] NOT NULL,
  [coluna_2]  [tipo] DEFAULT [valor],
  [status]    text NOT NULL DEFAULT 'ativo' CHECK (status IN ('ativo', 'inativo', 'arquivado')),
  -- Auditoria (obrigatório em toda tabela)
  created_at  timestamptz DEFAULT now() NOT NULL,
  updated_at  timestamptz DEFAULT now() NOT NULL
);

-- =============================================
-- ÍNDICES (definir baseado nas queries do item 9)
-- =============================================
-- Filtro por dono (quase sempre necessário)
CREATE INDEX idx_[tabela]_user_id
  ON public.[nome_tabela](user_id);

-- Ordenação padrão (mais recente primeiro)
CREATE INDEX idx_[tabela]_created_at
  ON public.[nome_tabela](created_at DESC);

-- [Índice adicional para coluna de filtro frequente]
-- CREATE INDEX idx_[tabela]_[coluna] ON public.[nome_tabela]([coluna]);

-- Full-text search (se feature tiver busca textual)
-- CREATE INDEX idx_[tabela]_fts
--   ON public.[nome_tabela] USING gin(to_tsvector('portuguese', [coluna_texto]));

-- =============================================
-- TRIGGER DE updated_at
-- =============================================
CREATE TRIGGER set_[tabela]_updated_at
BEFORE UPDATE ON public.[nome_tabela]
FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- =============================================
-- REALTIME (descomentar se necessário)
-- =============================================
-- ALTER PUBLICATION supabase_realtime ADD TABLE public.[nome_tabela];
```

### Relacionamentos

```
auth.users 1 ──< [nome_tabela] (user_id)
[nome_tabela] 1 ──< [tabela_filha] (se houver)
```

---

## 8. RLS Policies (Supabase)

> ⚠️ **RLS obrigatório em TODA tabela nova.** Sem políticas = acesso bloqueado para todos.

```sql
-- Habilitar RLS
ALTER TABLE public.[nome_tabela] ENABLE ROW LEVEL SECURITY;

-- =============================================
-- SELECT — Quem pode LER?
-- =============================================
CREATE POLICY "[tabela]: usuários leem seus próprios registros"
ON public.[nome_tabela] FOR SELECT
USING (auth.uid() = user_id);

-- Alternativa: dados públicos
-- USING (true);

-- Alternativa: apenas admin
-- USING (EXISTS (SELECT 1 FROM public.perfis WHERE id = auth.uid() AND role = 'admin'));

-- =============================================
-- INSERT — Quem pode CRIAR?
-- =============================================
CREATE POLICY "[tabela]: usuários criam seus próprios registros"
ON public.[nome_tabela] FOR INSERT
WITH CHECK (auth.uid() = user_id);

-- =============================================
-- UPDATE — Quem pode ATUALIZAR?
-- =============================================
CREATE POLICY "[tabela]: usuários atualizam seus próprios registros"
ON public.[nome_tabela] FOR UPDATE
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

-- =============================================
-- DELETE — Quem pode DELETAR?
-- =============================================
CREATE POLICY "[tabela]: usuários deletam seus próprios registros"
ON public.[nome_tabela] FOR DELETE
USING (auth.uid() = user_id);
```

**Testar policies no SQL Editor:**
```sql
SET request.jwt.claim.sub = '<uuid-do-usuario-teste>';
SET request.jwt.claims = '{"sub": "<uuid>", "role": "authenticated"}';
SELECT * FROM public.[nome_tabela]; -- deve retornar apenas dados do usuário
```

---

## 9. API / Server Actions

| Operação | Tipo | Nome / Rota | Auth | O que faz |
|----------|------|-------------|------|-----------|
| Criar | Server Action | `create[Entidade]()` | Obrigatória | [descrição] |
| Listar | Server Component | query direta no componente | [sim/não] | [descrição] |
| Buscar por ID | Server Component | query direta no componente | [sim/não] | [descrição] |
| Atualizar | Server Action | `update[Entidade]()` | Obrigatória | [descrição] |
| Deletar | Server Action | `delete[Entidade]()` | Obrigatória | [descrição] |
| [Específica] | [Route Handler] | `POST /api/[entidade]/[ação]` | [sim/não] | [descrição] |

### Padrão de Server Action

```typescript
// src/app/actions/[entidade].ts
"use server"

import { createClient } from "@/lib/supabase/server"
import { revalidatePath } from "next/cache"
import { z } from "zod"

const [entidade]Schema = z.object({
  [campo_1]: z.string().min(1, "Campo obrigatório"),
  [campo_2]: z.string().optional(),
})

export type [Entidade]FormState = {
  error?: string
  fieldErrors?: Record<string, string[]>
  success?: boolean
}

export async function create[Entidade](
  _prevState: [Entidade]FormState,
  formData: FormData
): Promise<[Entidade]FormState> {
  const supabase = createClient()

  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return { error: "Não autenticado" }

  const parsed = [entidade]Schema.safeParse(Object.fromEntries(formData))
  if (!parsed.success) {
    return { error: "Dados inválidos", fieldErrors: parsed.error.flatten().fieldErrors }
  }

  const { error } = await supabase
    .from("[tabela]")
    .insert({ ...parsed.data, user_id: user.id })

  if (error) return { error: error.message }

  revalidatePath("/[rota]")
  return { success: true }
}
```

---

## 10. Plano de Implementação

> ⚠️ **REGRA INVIOLÁVEL: cada fase deve ser deployável na Vercel SEM quebrar produção.**
> Migrations são sempre additive na v1 (adiciona colunas/tabelas, nunca remove).

### Fase 1 — Foundation: Schema + Tipos

**Critério para marcar como "deploy-ready":** Migration aplicada + tipos gerados + nenhum erro no build.

- [ ] Escrever `supabase/migrations/$(date +%Y%m%d%H%M%S)_[nome].sql` com tabelas, índices, triggers
- [ ] Configurar RLS policies no mesmo arquivo de migration
- [ ] Rodar `supabase db push` (local + staging)
- [ ] Gerar tipos: `supabase gen types typescript --linked > src/types/supabase.ts`
- [ ] Commit + push → verificar deploy na Vercel sem erros
- [ ] ✅ **Deploy-ready**

### Fase 2 — Backend: Server Actions + Lógica

**Critério:** Todas as operações CRUD funcionando via Supabase Studio / curl.

- [ ] Criar `src/app/actions/[entidade].ts` com Server Actions
- [ ] Criar Route Handlers em `src/app/api/...` (apenas se necessário)
- [ ] Testar operações: criar, listar, atualizar, deletar
- [ ] Validar RLS: usuário A não acessa dados do usuário B
- [ ] Commit + push → verificar deploy
- [ ] ✅ **Deploy-ready**

### Fase 3 — Frontend: UI Básica Funcional

**Critério:** Fluxo principal completo e usável, sem polish.

- [ ] Criar `src/app/[rota]/page.tsx` (Server Component com busca inicial)
- [ ] Criar `src/app/[rota]/[id]/page.tsx` (se necessário)
- [ ] Criar componentes: form, list/table, card
- [ ] Implementar todos os estados: loading (skeleton), vazio, erro, sucesso
- [ ] Validação client-side com Zod + react-hook-form
- [ ] Commit + push → verificar deploy
- [ ] ✅ **Deploy-ready**

### Fase 4 — Polish: UX + Performance + Acessibilidade

**Critério:** Passa em todos os critérios de aceite da Seção 11.

- [ ] Otimistic UI updates nas mutations
- [ ] Mobile responsiveness (testar em 375px e 768px)
- [ ] Acessibilidade: aria-labels, focus management, skip links
- [ ] Performance: Lighthouse > 90 (Performance, Accessibility, Best Practices)
- [ ] Testes manuais do fluxo completo em staging
- [ ] Commit + push → deploy final
- [ ] ✅ **Deploy-ready — pronto para produção**

---

## 11. Critérios de Aceite

> Formato obrigatório: verificável por um humano em menos de 5 minutos.
> INVÁLIDO: "funcionar corretamente" · VÁLIDO: "Ao clicar em Salvar com campo obrigatório vazio, exibir mensagem de erro abaixo do campo em menos de 200ms"

### Funcionalidade Core

- [ ] [Ação principal] funciona para usuário autenticado do início ao fim
- [ ] [Ação secundária] funciona sem erros
- [ ] Usuário não autenticado acessando rota protegida é redirecionado para `/login` com `next` param
- [ ] Usuário A não consegue ver, editar ou deletar dados do Usuário B (testar via DevTools ou curl)

### UX e Interface

- [ ] Estado **loading**: exibe skeleton (não spinner isolado) enquanto dados carregam
- [ ] Estado **vazio**: exibe ilustração + mensagem + botão de ação primária
- [ ] Estado **erro**: exibe toast com mensagem legível + botão "Tentar novamente"
- [ ] Estado **sucesso**: exibe toast + atualiza UI sem reload completo da página
- [ ] Layout mobile (375px) não tem overflow horizontal
- [ ] Layout desktop (1440px) está alinhado ao design system

### Performance

- [ ] API responde em < 500ms no P95 (verificar em Supabase Dashboard → Logs)
- [ ] LCP < 2.5s no Lighthouse (modo Incognito, sem extensões)
- [ ] Nenhuma query N+1 (verificar no Supabase Dashboard → Query Performance)
- [ ] Build do Next.js passa sem erros (`pnpm build`)

### Segurança

- [ ] RLS testado para cada operação (SELECT, INSERT, UPDATE, DELETE)
- [ ] Inputs com caracteres especiais não causam erros inesperados
- [ ] Campos obrigatórios validados tanto no client (Zod) quanto via NOT NULL no banco
- [ ] Nenhuma chave secreta exposta no client (verificar bundle via `pnpm build`)

---

## 12. Riscos e Perguntas em Aberto

| # | Risco / Questão | Prob. | Impacto | Mitigação / Responsável |
|---|-----------------|-------|---------|------------------------|
| R-01 | [Risco técnico: ex: migração pode ser lenta em tabela grande] | Média | Alto | [Mitigação: ex: rodar migration fora do horário de pico] |
| R-02 | [Risco de produto: ex: usuários podem não entender o novo fluxo] | Baixa | Médio | [Mitigação: ex: onboarding tooltip na primeira visita] |
| Q-01 | [Pergunta em aberto que precisa de resposta antes de codar a Fase X] | — | — | Responder antes de iniciar Fase [N] |

---

## Próximos Passos — Executar Após Aprovação do PRD

```bash
# 1. Criar branch da feature
git checkout -b feature/[nome-da-feature]

# 2. Criar arquivo de migration
touch supabase/migrations/$(date +%Y%m%d%H%M%S)_[nome_da_feature].sql

# 3. Após escrever e aplicar o schema:
supabase db push
supabase gen types typescript --linked > src/types/supabase.ts
git add src/types/supabase.ts

# 4. Abrir PR Draft no GitHub para rastrear progresso
gh pr create --draft \
  --title "feat: [Nome da Feature]" \
  --body "## PRD

Implementação da feature [Nome].

## Checklist de Fases

- [ ] Fase 1: Schema + Tipos (migration + RLS + gen types)
- [ ] Fase 2: Backend (Server Actions + validação)
- [ ] Fase 3: Frontend (UI básica funcional)
- [ ] Fase 4: Polish (UX + performance + acessibilidade)

## Critérios de Aceite

Ver seção 11 do PRD."
```

---

## Regras de Qualidade — Aplicadas Automaticamente

| Regra | INVÁLIDO | VÁLIDO |
|-------|----------|--------|
| Requisitos concretos | "deve ser rápido" | "deve responder em < 500ms no P95" |
| Out of Scope obrigatório | PRD sem Out of Scope | Mínimo 2 itens sempre |
| Schema antes de UI | Desenhar tela antes do banco | Definir tabelas antes dos componentes |
| Deploy incremental | Fase que quebra produção | Cada fase é additive e segura |
| RLS em tudo | Tabela sem RLS | `ENABLE ROW LEVEL SECURITY` + 4 policies |
| Tipos sempre gerados | Usar `any` ou tipos manuais | `supabase gen types typescript --linked` |
| Critérios verificáveis | "funcionar corretamente" | Comportamento observável em < 5 min |

---

---

# Referência por Tipo de Feature

---

## 🔐 Autenticação

**Gatilhos:** login, cadastro, reset de senha, OAuth, magic link, proteção de rotas, sessão, logout.

### Armadilhas Comuns

- Usar `supabase-js` no Server Component em vez de `@supabase/ssr` → sessão não persiste
- Não criar `src/middleware.ts` → token expira e usuário é deslogado silenciosamente
- `redirectTo` com domínio errado → OAuth não redireciona após login
- Não criar `/auth/callback/route.ts` → código de autorização não é trocado por sessão
- Expor `SUPABASE_SERVICE_ROLE_KEY` em Client Component → bypass total do RLS

### Tabelas e Triggers Padrão

```sql
-- Tabela de perfis (extensão do auth.users)
CREATE TABLE public.perfis (
  id         uuid REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  nome       text,
  avatar_url text,
  role       text DEFAULT 'user' CHECK (role IN ('user', 'admin', 'moderador')),
  created_at timestamptz DEFAULT now() NOT NULL,
  updated_at timestamptz DEFAULT now() NOT NULL
);

ALTER TABLE public.perfis ENABLE ROW LEVEL SECURITY;

CREATE POLICY "perfis: usuários leem qualquer perfil"
ON public.perfis FOR SELECT USING (true);

CREATE POLICY "perfis: usuários editam seu próprio perfil"
ON public.perfis FOR UPDATE
USING (auth.uid() = id) WITH CHECK (auth.uid() = id);

-- Trigger: criar perfil automaticamente após signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER LANGUAGE plpgsql SECURITY DEFINER SET search_path = public AS $$
BEGIN
  INSERT INTO public.perfis (id, nome, avatar_url)
  VALUES (
    NEW.id,
    NEW.raw_user_meta_data->>'full_name',
    NEW.raw_user_meta_data->>'avatar_url'
  );
  RETURN NEW;
END;
$$;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

### Fases Típicas

1. Schema (perfis + trigger) + RLS
2. Configurar `middleware.ts` + `/auth/callback/route.ts` + Server/Client supabase clients
3. UI: `LoginForm`, `SignUpForm`, `ForgotPasswordForm`, redirect pós-login
4. Proteção de rotas, loading states, avatar upload

### Out of Scope Típico

2FA/TOTP, SSO empresarial (SAML), login por CPF/CNPJ, autenticação biométrica, múltiplas sessões simultâneas visíveis.

---

## 📋 Listagem / Busca

**Gatilhos:** tabela de dados, grid, lista, paginação, filtros, ordenação, busca, search.

### Armadilhas Comuns

- Buscar todos os dados e filtrar no client → performance horrível em produção
- Paginação com `OFFSET` alto → lenta em tabelas grandes (preferir cursor-based)
- Índices ausentes em colunas de filtro/ordenação → queries lentas
- Client Component buscando dados que poderiam ser Server Component → flash de conteúdo

### Índices Obrigatórios

```sql
-- Filtro por dono (quase sempre necessário)
CREATE INDEX idx_[tabela]_user_id ON public.[tabela](user_id);

-- Ordenação padrão
CREATE INDEX idx_[tabela]_created_at ON public.[tabela](created_at DESC);

-- Filtro por status/categoria (se existir)
CREATE INDEX idx_[tabela]_status ON public.[tabela](status);

-- Busca full-text em português
CREATE INDEX idx_[tabela]_fts
  ON public.[tabela]
  USING gin(to_tsvector('portuguese', titulo || ' ' || coalesce(descricao, '')));
```

### URL State para Filtros

```typescript
// Sempre usar useSearchParams — estado no URL é sharable e sobrevive ao back button
const searchParams = useSearchParams()
const router = useRouter()
const pathname = usePathname()

const status = searchParams.get('status') ?? 'all'
const q = searchParams.get('q') ?? ''
const pagina = Number(searchParams.get('pagina') ?? '1')

function updateFilter(key: string, value: string) {
  const params = new URLSearchParams(searchParams)
  if (value) params.set(key, value)
  else params.delete(key)
  params.delete('pagina') // resetar paginação ao filtrar
  router.push(`${pathname}?${params.toString()}`)
}
```

### Paginação no Supabase

```typescript
const ITEMS_PER_PAGE = 20
const from = (pagina - 1) * ITEMS_PER_PAGE
const to = from + ITEMS_PER_PAGE - 1

const { data, count } = await supabase
  .from('[tabela]')
  .select('*', { count: 'exact' })
  .eq('user_id', userId)
  .ilike('titulo', `%${q}%`) // busca simples
  // .textSearch('fts_col', q) // busca full-text
  .order('created_at', { ascending: false })
  .range(from, to)

const totalPages = Math.ceil((count ?? 0) / ITEMS_PER_PAGE)
```

### Out of Scope Típico

Exportação CSV/Excel, busca semântica por embeddings, filtros salvos/favoritos, busca cross-tabela, infinite scroll (se paginação for o padrão escolhido).

---

## 📝 Formulários / CRUD

**Gatilhos:** criar, editar, deletar, formulário, cadastro de entidade, gerenciar.

### Armadilhas Comuns

- Delete sem confirmação → usuários deletam dados sem querer
- Server Action que lança exceção em vez de retornar `{ error }` → crash na UI
- Campos de arquivo como base64 no banco → coluna cresce indefinidamente
- `revalidatePath` ausente → UI mostra dados obsoletos após mutation
- Duplo submit → criar registro duplicado (usar `useFormStatus` ou desabilitar botão)

### Padrão Server Action com useActionState

```typescript
// src/app/actions/[entidade].ts
"use server"
import { createClient } from "@/lib/supabase/server"
import { revalidatePath } from "next/cache"
import { z } from "zod"

const schema = z.object({
  titulo: z.string().min(1, "Título é obrigatório").max(200),
  descricao: z.string().optional(),
})

export type FormState = {
  error?: string
  fieldErrors?: Record<string, string[]>
  success?: boolean
}

export async function createItem(_: FormState, formData: FormData): Promise<FormState> {
  const supabase = createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return { error: "Sessão expirada. Faça login novamente." }

  const parsed = schema.safeParse(Object.fromEntries(formData))
  if (!parsed.success) return {
    error: "Corrija os erros abaixo.",
    fieldErrors: parsed.error.flatten().fieldErrors
  }

  const { error } = await supabase
    .from("items")
    .insert({ ...parsed.data, user_id: user.id })

  if (error) return { error: "Erro ao salvar. Tente novamente." }

  revalidatePath("/items")
  return { success: true }
}
```

### Upload de Arquivo (Supabase Storage)

```typescript
async function uploadFile(file: File, userId: string) {
  const supabase = createClient()
  const ext = file.name.split('.').pop()
  const path = `${userId}/${crypto.randomUUID()}.${ext}`

  const { error } = await supabase.storage
    .from('[bucket]')
    .upload(path, file, { cacheControl: '3600', upsert: false })

  if (error) throw error

  const { data: { publicUrl } } = supabase.storage
    .from('[bucket]')
    .getPublicUrl(path)

  return publicUrl
}
```

### Out of Scope Típico

Import em lote via CSV, histórico de edições/auditoria, soft delete com restore, versionamento de registros, merge/deduplicação de registros.

---

## 📊 Dashboard / Analytics

**Gatilhos:** dashboard, métricas, KPIs, gráfico, relatório, estatísticas, resumo, analytics.

### Armadilhas Comuns

- Múltiplas queries sequenciais quando uma RPC resolve tudo → latência desnecessária
- Calcular métricas no JavaScript → devagar e inconsistente com o banco
- Sem cache → dashboard rebusca os mesmos dados a cada visita
- Recharts em SSR sem `"use client"` → erro de hydration

### RPC para Métricas Agregadas

```sql
-- Função que retorna todas as métricas do dashboard em uma query
CREATE OR REPLACE FUNCTION get_dashboard_metrics(p_user_id uuid)
RETURNS jsonb LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE
  result jsonb;
BEGIN
  SELECT jsonb_build_object(
    'total',          COUNT(*),
    'este_mes',       COUNT(*) FILTER (WHERE created_at > date_trunc('month', now())),
    'crescimento',    ROUND(
      (COUNT(*) FILTER (WHERE created_at > date_trunc('month', now()))::numeric /
       NULLIF(COUNT(*) FILTER (WHERE created_at > date_trunc('month', now() - interval '1 month')
                                  AND created_at < date_trunc('month', now())), 0) - 1) * 100, 1
    ),
    'top_categoria',  mode() WITHIN GROUP (ORDER BY categoria)
  )
  INTO result
  FROM public.[tabela]
  WHERE user_id = p_user_id;

  RETURN result;
END;
$$;
```

### Cache com unstable_cache

```typescript
import { unstable_cache } from "next/cache"
import { createClient } from "@/lib/supabase/server"

export const getDashboardMetrics = unstable_cache(
  async (userId: string) => {
    const supabase = createClient()
    const { data, error } = await supabase
      .rpc('get_dashboard_metrics', { p_user_id: userId })
    if (error) throw error
    return data
  },
  ['dashboard-metrics'],
  {
    revalidate: 300,        // revalidar a cada 5 minutos
    tags: ['dashboard'],    // invalidar com revalidateTag('dashboard') após mutations
  }
)
```

### Out of Scope Típico

Exportação de relatórios PDF/Excel, comparação entre períodos customizados, alertas automáticos via email, drill-down em subcategorias, dashboards por time/organização.

---

## 🔌 Integração com API Externa

**Gatilhos:** integração, webhook, Stripe, PagSeguro, Resend, SendGrid, OpenAI, Maps, API de terceiro.

### Armadilhas Comuns

- Chamar API externa no Client Component → expõe API key no bundle
- Não validar assinatura HMAC do webhook → segurança zero
- Não salvar `external_id` → impossível reconciliar dados
- Não tratar rate limiting → erros 429 em cascata
- Processar webhook mais de uma vez → duplicar pedidos/cobranças

### Padrão de Webhook com Idempotência

```typescript
// src/app/api/webhooks/[provider]/route.ts
import { headers } from "next/headers"
import crypto from "crypto"
import { createClient } from "@/lib/supabase/server"

export async function POST(request: Request) {
  const body = await request.text()
  const signature = headers().get("x-webhook-signature") ?? ""

  // 1. Validar assinatura HMAC
  const expected = crypto
    .createHmac("sha256", process.env.WEBHOOK_SECRET!)
    .update(body)
    .digest("hex")

  if (!crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(`sha256=${expected}`))) {
    return new Response("Unauthorized", { status: 401 })
  }

  const event = JSON.parse(body)
  const supabase = createClient()

  // 2. Idempotência — verificar se já processamos este evento
  const { data: existing } = await supabase
    .from("webhook_events")
    .select("id")
    .eq("external_id", event.id)
    .single()

  if (existing) {
    return new Response("Already processed", { status: 200 })
  }

  // 3. Salvar evento (marcar como processado)
  await supabase.from("webhook_events").insert({
    provider: "[provider]",
    external_id: event.id,
    event_type: event.type,
    payload: event,
  })

  // 4. Processar evento
  switch (event.type) {
    case "[provider].event_type":
      // lógica específica
      break
  }

  return new Response("OK")
}
```

### Tabela de Idempotência

```sql
CREATE TABLE public.webhook_events (
  id           uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  provider     text NOT NULL,
  external_id  text NOT NULL,
  event_type   text NOT NULL,
  payload      jsonb NOT NULL,
  processed_at timestamptz DEFAULT now() NOT NULL,
  UNIQUE(provider, external_id) -- evita duplicatas por provider
);
```

### Out of Scope Típico

Retry automático de webhooks falhos, dashboard de status de integrações, múltiplos provedores simultâneos, circuit breaker automático.

---

## ⚡ Realtime com Supabase

**Gatilhos:** tempo real, realtime, chat, notificações ao vivo, feed, colaboração, status ao vivo, live.

### Armadilhas Comuns

- Subscription sem cleanup (`return () => supabase.removeChannel(channel)`) → memory leak
- Busca inicial dentro do `useEffect` → flash de estado vazio
- Subscription sem `filter` → recebe eventos de todos os usuários
- Tabela sem `ALTER PUBLICATION supabase_realtime ADD TABLE` → subscription nunca dispara
- RLS bloqueando eventos → lembrar que RLS de SELECT controla o Realtime

### Padrão Arquitetural (Server + Client)

```typescript
// SERVER COMPONENT — busca dados iniciais (sem flash)
// src/app/[feature]/page.tsx
export default async function Page({ params }: { params: { id: string } }) {
  const supabase = createClient() // server client
  const { data: initialData } = await supabase
    .from("[tabela]")
    .select("*, autor:perfis(nome, avatar_url)")
    .eq("[filtro]", params.id)
    .order("created_at")

  return <RealtimeClient id={params.id} initialData={initialData ?? []} />
}

// CLIENT COMPONENT — updates em tempo real
// src/app/[feature]/_components/realtime-client.tsx
"use client"
import { useEffect, useState } from "react"
import { createClient } from "@/lib/supabase/client"
import type { Database } from "@/types/supabase"

type Item = Database["public"]["Tables"]["[tabela]"]["Row"]

export function RealtimeClient({ id, initialData }: { id: string; initialData: Item[] }) {
  const [items, setItems] = useState<Item[]>(initialData)
  const supabase = createClient() // browser client

  useEffect(() => {
    const channel = supabase
      .channel(`[tabela]:${id}`)
      .on(
        "postgres_changes",
        {
          event: "*", // INSERT | UPDATE | DELETE | *
          schema: "public",
          table: "[tabela]",
          filter: `[coluna_filtro]=eq.${id}`,
        },
        (payload) => {
          if (payload.eventType === "INSERT") {
            setItems((prev) => [...prev, payload.new as Item])
          }
          if (payload.eventType === "UPDATE") {
            setItems((prev) => prev.map((i) => i.id === payload.new.id ? payload.new as Item : i))
          }
          if (payload.eventType === "DELETE") {
            setItems((prev) => prev.filter((i) => i.id !== payload.old.id))
          }
        }
      )
      .subscribe()

    return () => { supabase.removeChannel(channel) }
  }, [id, supabase])

  return (
    <div>
      {items.map((item) => (
        <div key={item.id}>{/* render item */}</div>
      ))}
    </div>
  )
}
```

### Habilitar Realtime

```sql
-- Na migration — ANTES de qualquer subscription funcionar
ALTER PUBLICATION supabase_realtime ADD TABLE public.[tabela];
```

### Out of Scope Típico

Indicadores de presença (quem está online), typing indicators, mensagens com mídia/anexos (v1), histórico com busca full-text, compressão de payload para canais com alto volume.
