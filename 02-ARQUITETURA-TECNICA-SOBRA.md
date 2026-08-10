# SOBRA — ARQUITETURA TÉCNICA DETALHADA

**Stack**: Next.js 15 | Supabase (PostgreSQL + Auth) | Stripe | TypeScript

---

## 1. VISÃO GERAL DA ARQUITETURA

```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND (Next.js 15)                     │
│  ├── app/              (App Router)                          │
│  ├── components/       (React components)                    │
│  ├── lib/              (utils, helpers, API clients)        │
│  └── public/           (assets, imagens)                    │
└─────────────────────────────────────────────────────────────┘
                              ↓ (API Routes)
┌─────────────────────────────────────────────────────────────┐
│                  BACKEND (Next.js API Routes)               │
│  ├── api/auth/         (login, cadastro, logout)            │
│  ├── api/despesas/     (CRUD despesas)                      │
│  ├── api/metas/        (CRUD metas — Premium)               │
│  ├── api/endividamentos/ (CRUD endividamentos/cartões)     │
│  ├── api/relatorios/   (PDF, CSV export)                    │
│  ├── api/integracao/   (Open Finance, Stripe webhooks)     │
│  └── middleware/       (auth, RLS verification)             │
└─────────────────────────────────────────────────────────────┘
                              ↓ (Supabase SDK)
┌─────────────────────────────────────────────────────────────┐
│              SUPABASE (PostgreSQL + Auth + Storage)         │
│  ├── auth.users        (autenticação nativa)                │
│  ├── finances.transactions  (despesas/receitas)            │
│  ├── finances.goals         (metas)                        │
│  ├── finances.debts         (endividamentos/cartões)       │
│  ├── finances.card_statements (faturas de cartão)          │
│  ├── stripe.subscriptions    (histórico de pagamento)      │
│  └── storage/          (PDFs exportados, backups)          │
└─────────────────────────────────────────────────────────────┘
                              ↓ (Webhooks)
┌─────────────────────────────────────────────────────────────┐
│           EXTERNOS: Stripe, Open Finance, Email             │
│  ├── Stripe (payment processing)                            │
│  ├── Pluggy (Open Finance integration)                      │
│  ├── Resend (transacional emails)                           │
│  └── Twilio (SMS opcional para Premium)                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. SCHEMA DO BANCO DE DADOS (Supabase PostgreSQL)

### **2.1 — Autenticação**

Usa `auth.users` nativa do Supabase — não precisa de tabela customizada.

```sql
-- Supabase cria automaticamente:
-- auth.users (id, email, encrypted_password, email_confirmed_at, ...)
```

### **2.2 — Tabelas de Finanças**

```sql
-- ============ FINANCEIRO ============

-- Transações (despesas/receitas)
CREATE TABLE finances.transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  type TEXT NOT NULL CHECK (type IN ('expense', 'income')), -- 'expense' ou 'income'
  description TEXT NOT NULL,
  category TEXT NOT NULL,
  amount DECIMAL(12, 2) NOT NULL,
  transaction_date DATE NOT NULL DEFAULT CURRENT_DATE,
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  -- Índices para performance
  CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES auth.users(id)
);

CREATE INDEX idx_transactions_user_date ON finances.transactions(user_id, transaction_date DESC);
CREATE INDEX idx_transactions_category ON finances.transactions(user_id, category);


-- Metas de poupança (Premium apenas)
CREATE TABLE finances.goals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  target_amount DECIMAL(12, 2) NOT NULL,
  current_amount DECIMAL(12, 2) DEFAULT 0,
  target_date DATE NOT NULL,
  status TEXT DEFAULT 'active' CHECK (status IN ('active', 'completed', 'abandoned')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  CONSTRAINT chk_target_future CHECK (target_date > CURRENT_DATE),
  CONSTRAINT chk_amount_positive CHECK (target_amount > 0)
);

CREATE INDEX idx_goals_user_status ON finances.goals(user_id, status);


-- Endividamentos (Pro + Premium)
CREATE TABLE finances.debts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL, -- ex: "Empréstimo Banco X"
  debt_type TEXT NOT NULL CHECK (debt_type IN ('personal_loan', 'credit_card', 'other')),
  original_amount DECIMAL(12, 2) NOT NULL,
  remaining_amount DECIMAL(12, 2) NOT NULL,
  monthly_payment DECIMAL(12, 2),
  interest_rate DECIMAL(5, 2), -- ex: 2.5% ao mês
  start_date DATE NOT NULL,
  end_date DATE,
  status TEXT DEFAULT 'active' CHECK (status IN ('active', 'paid', 'cancelled')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_debts_user_status ON finances.debts(user_id, status);


-- Faturas de cartão de crédito (Premium apenas)
CREATE TABLE finances.card_statements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  card_name TEXT NOT NULL, -- ex: "Nubank"
  statement_date DATE NOT NULL,
  due_date DATE NOT NULL,
  total_amount DECIMAL(12, 2) NOT NULL,
  minimum_payment DECIMAL(12, 2),
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'partial', 'paid', 'overdue')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_card_statements_user_date ON finances.card_statements(user_id, due_date DESC);
```

### **2.3 — Tabelas de Pagamento e Subscrição**

```sql
-- ============ STRIPE & BILLING ============

-- Registros de pagamento único
CREATE TABLE stripe.payment_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  stripe_session_id TEXT UNIQUE NOT NULL,
  stripe_customer_id TEXT,
  tier TEXT NOT NULL CHECK (tier IN ('sobra', 'sobra_pro', 'sobra_premium')),
  amount DECIMAL(10, 2) NOT NULL,
  currency TEXT DEFAULT 'BRL',
  status TEXT NOT NULL CHECK (status IN ('pending', 'succeeded', 'failed', 'canceled')),
  paid_at TIMESTAMP,
  expires_at TIMESTAMP, -- para controle de acesso (se houver expiração)
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  metadata JSONB -- dados adicionais (coupon, promo, etc)
);

CREATE INDEX idx_payment_events_user ON stripe.payment_events(user_id);
CREATE INDEX idx_payment_events_status ON stripe.payment_events(status);
```

### **2.4 — Tabelas de Integrações**

```sql
-- ============ INTEGRAÇÕES ============

-- Histórico de sincronização Open Finance (Premium)
CREATE TABLE integrations.open_finance_sync (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  provider_id TEXT NOT NULL, -- ex: "pluggy"
  account_id TEXT NOT NULL,
  last_sync_at TIMESTAMP,
  sync_status TEXT DEFAULT 'pending' CHECK (sync_status IN ('pending', 'syncing', 'success', 'failed')),
  error_message TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sync_user_status ON integrations.open_finance_sync(user_id, sync_status);
```

---

## 3. ROW LEVEL SECURITY (RLS) POLICIES

Cada tabela tem uma política: **usuário só vê seus próprios dados**.

```sql
-- ============ RLS POLICIES ============

-- transactions
ALTER TABLE finances.transactions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can see their own transactions"
  ON finances.transactions
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert their own transactions"
  ON finances.transactions
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update their own transactions"
  ON finances.transactions
  FOR UPDATE USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete their own transactions"
  ON finances.transactions
  FOR DELETE USING (auth.uid() = user_id);

-- (Repetir para goals, debts, card_statements, etc)
```

---

## 4. FLUXO DE AUTENTICAÇÃO

### **4.1 — Cadastro**

```
User clicks "Cadastre-se"
        ↓
Form: Email + Password + Tier selection
        ↓
POST /api/auth/register
        ↓
Supabase Auth: create user → returns JWT
        ↓
Backend: 
  - Create stripe.payment_events record (pending)
  - Generate Stripe checkout link
        ↓
Redirect to Stripe Checkout (tier-specific price)
        ↓
On success: webhook Stripe → stripe.payment_events.status = 'succeeded'
        ↓
Frontend detects payment → redirect to app
```

### **4.2 — Login**

```
User enters Email + Password
        ↓
POST /api/auth/login
        ↓
Supabase Auth: authenticate → returns JWT + user object
        ↓
Backend:
  - Verify stripe.payment_events: status = 'succeeded'
  - Check tier from payment record
  - Attach tier to JWT claim (opcional)
        ↓
Set httpOnly cookie with JWT
        ↓
Redirect to /app/dashboard
```

### **4.3 — Verificação de Tier no Frontend**

```typescript
// No middleware ou no layout raiz
const user = await getUser();
const tier = await getTierFromPayment(user.id); // 'sobra', 'sobra_pro', 'sobra_premium'

if (pathname === '/app/metas' && tier !== 'sobra_premium') {
  redirect('/app/upsell-premium');
}
```

---

## 5. API ROUTES DETALHADAS

### **5.1 — Auth Routes**

```
POST   /api/auth/register
       Body: { email, password, tier }
       Response: { session_id, checkout_url }

POST   /api/auth/login
       Body: { email, password }
       Response: { user, tier, jwt }

POST   /api/auth/logout
       Response: { ok: true }

GET    /api/auth/me
       Response: { user, tier, subscription_status }
```

### **5.2 — Despesas Routes**

```
GET    /api/despesas
       Query: ?start_date=2026-01-01&end_date=2026-01-31&category=alimentacao
       Response: [...transactions]

POST   /api/despesas
       Body: { description, category, amount, transaction_date, type }
       Response: { id, ... } (nova transação)

PUT    /api/despesas/:id
       Body: { description, category, amount, ... }
       Response: { id, ... }

DELETE /api/despesas/:id
       Response: { ok: true }

GET    /api/despesas/stats
       Query: ?period=month|year
       Response: { total_income, total_expense, by_category: {...}, balance }
```

### **5.3 — Metas Routes (Premium)**

```
GET    /api/metas
       Response: [...goals]

POST   /api/metas
       Body: { name, target_amount, target_date, current_amount }
       Response: { id, ... }

PUT    /api/metas/:id
       Body: { name, target_amount, current_amount, status }
       Response: { id, ... }

DELETE /api/metas/:id
       Response: { ok: true }

GET    /api/metas/:id/progress
       Response: { percent, monthly_target, months_remaining }
```

### **5.4 — Endividamentos Routes (Pro/Premium)**

```
GET    /api/endividamentos
       Response: [...debts]

POST   /api/endividamentos
       Body: { name, debt_type, original_amount, monthly_payment, interest_rate, end_date }
       Response: { id, ... }

PUT    /api/endividamentos/:id
       Body: { ... }
       Response: { id, ... }

DELETE /api/endividamentos/:id
       Response: { ok: true }

GET    /api/endividamentos/simulacao
       Query: ?income=5000
       Response: { available_credit, max_debt_ratio }
```

### **5.5 — Cartões de Crédito (Premium)**

```
GET    /api/cartoes
       Response: [...card_statements]

POST   /api/cartoes
       Body: { card_name, statement_date, due_date, total_amount, minimum_payment }
       Response: { id, ... }

PUT    /api/cartoes/:id
       Body: { status, ... }
       Response: { id, ... }

GET    /api/cartoes/alertas
       Response: { cartoes_vencendo, atraso_detectado, dicas_pagamento }
```

### **5.6 — Relatórios (Pro/Premium)**

```
GET    /api/relatorios/pdf
       Query: ?type=monthly|annual&month=01&year=2026
       Response: PDF file (stream)

GET    /api/relatorios/csv
       Query: ?start_date=2026-01-01&end_date=2026-01-31
       Response: CSV file
```

### **5.7 — Integração Open Finance (Premium)**

```
POST   /api/integracao/pluggy/auth
       Response: { auth_url }

POST   /api/integracao/pluggy/callback
       Body: { provider_id, account_id }
       Backend: sync transactions from Open Finance → finances.transactions

GET    /api/integracao/pluggy/status
       Response: { sync_status, last_sync, next_sync }
```

### **5.8 — Stripe Webhooks**

```
POST   /api/webhooks/stripe
       Event types:
       - checkout.session.completed
       - payment_intent.succeeded
       - payment_intent.payment_failed
       
       Action: Update stripe.payment_events, email confirmation, etc.
```

---

## 6. FLUXO DE DADOS: EXEMPLO (Usuário Nova Despesa)

```
1. Frontend (React):
   User preenche form: "Supermercado, Alimentação, R$ 150"
   → POST /api/despesas
   → Body: { description: 'Supermercado', category: 'alimentacao', amount: 150, type: 'expense' }

2. Backend (Next.js API Route):
   - Verify JWT (middleware)
   - Extract user_id from JWT
   - Validate input
   - INSERT into finances.transactions (user_id, description, category, amount, ...)
   → RLS: INSERT só funciona se auth.uid() = user_id

3. Database (PostgreSQL):
   - Transaction inserted
   - Index atualizado (user_id, transaction_date)
   - Trigger (se houver): atualizar cache, enviar notificação

4. Backend Response:
   { id: 'uuid...', user_id: 'uuid...', description: 'Supermercado', ... }

5. Frontend (React):
   - Update state (React Query / SWR cache)
   - Re-render dashboard com nova despesa
   - Animação de confirmação
```

---

## 7. SEGURANÇA

### **7.1 — Autenticação**

- ✅ Supabase Auth (JWT + session)
- ✅ httpOnly cookies (previne XSS)
- ✅ CSRF protection (Supabase handles)
- ✅ Rate limiting nas auth routes

### **7.2 — Dados Sensíveis**

- ✅ Criptografia de cartões (no backend, via Supabase)
- ✅ HTTPS obrigatório
- ✅ RLS policies (database-level)
- ✅ Não logar dados financeiros

### **7.3 — Stripe**

- ✅ Webhook signature verification
- ✅ Nunca armazenar full credit card (Stripe handles)
- ✅ Use Stripe Elements (no PCI risk)

### **7.4 — Open Finance (Premium)**

- ✅ Armazenar apenas token de acesso (criptografado)
- ✅ Renovar token conforme expiração
- ✅ User pode revogar acesso a qualquer momento

---

## 8. AMBIENTE (.env.local)

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://[project].supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ... # Servidor apenas

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Pricing (por tier)
STRIPE_SOBRA_PRICE_ID=price_...
STRIPE_SOBRA_PRO_PRICE_ID=price_...
STRIPE_SOBRA_PREMIUM_PRICE_ID=price_...

# Open Finance (Premium)
PLUGGY_CLIENT_ID=...
PLUGGY_CLIENT_SECRET=...

# Email
RESEND_API_KEY=re_...

# URL
NEXT_PUBLIC_APP_URL=https://sobra.com.br
```

---

## 9. DEPLOY (Vercel + Supabase)

```
Vercel (Next.js frontend + API routes):
  - Deployment: git push → vercel.com
  - Environment variables: setup em project settings
  - Edge functions (opcional): rate limiting, auth checks

Supabase (Database + Auth + Storage):
  - Managed PostgreSQL
  - Auto backups
  - RLS enabled
  - Webhooks → Vercel (Stripe events)
```

---

## 10. ESTRUTURA DE PASTAS DO PROJETO

```
sobra-saas/
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   ├── register/page.tsx
│   │   └── layout.tsx
│   ├── (app)/
│   │   ├── dashboard/page.tsx
│   │   ├── despesas/page.tsx
│   │   ├── metas/page.tsx (Premium)
│   │   ├── endividamentos/page.tsx (Pro/Premium)
│   │   ├── cartoes/page.tsx (Premium)
│   │   ├── relatorios/page.tsx (Pro/Premium)
│   │   └── layout.tsx
│   ├── api/
│   │   ├── auth/
│   │   │   ├── register/route.ts
│   │   │   ├── login/route.ts
│   │   │   ├── logout/route.ts
│   │   │   └── me/route.ts
│   │   ├── despesas/
│   │   │   ├── route.ts (GET, POST)
│   │   │   ├── [id]/route.ts (PUT, DELETE)
│   │   │   ├── stats/route.ts
│   │   ├── metas/
│   │   │   ├── route.ts
│   │   │   ├── [id]/route.ts
│   │   ├── endividamentos/
│   │   ├── cartoes/
│   │   ├── relatorios/
│   │   ├── integracao/
│   │   └── webhooks/
│   │       └── stripe/route.ts
│   ├── middleware.ts
│   └── layout.tsx
├── components/
│   ├── auth/
│   │   ├── LoginForm.tsx
│   │   └── RegisterForm.tsx
│   ├── dashboard/
│   │   ├── KPICards.tsx
│   │   ├── ExpenseChart.tsx
│   │   └── RecentTransactions.tsx
│   ├── despesas/
│   │   ├── ExpenseForm.tsx
│   │   ├── ExpenseList.tsx
│   │   └── ExpenseFilters.tsx
│   ├── metas/
│   │   ├── GoalForm.tsx
│   │   ├── GoalCard.tsx
│   │   └── PlantAnimation.tsx
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Card.tsx
│   │   └── ...
│   └── layout/
│       ├── Sidebar.tsx
│       ├── Topbar.tsx
│       └── ...
├── lib/
│   ├── supabase.ts (client)
│   ├── supabase-server.ts (server)
│   ├── stripe.ts
│   ├── auth.ts
│   ├── api-client.ts
│   └── types.ts
├── styles/
│   └── globals.css
├── public/
│   ├── images/
│   └── ...
├── .env.local (gitignored)
├── .eslintrc.json
├── tsconfig.json
├── tailwind.config.js
└── package.json
```

