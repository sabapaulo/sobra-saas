# SOBRA — SCRIPTS SQL PARA SUPABASE

Copie e cole cada script no **SQL Editor** do Supabase (um por vez, aguarde completar).

---

## 📋 SCRIPT 1: Criar Tabelas

Copie tudo abaixo e rode no Supabase SQL Editor:

```sql
-- ============================================
-- SCRIPT 1: CRIAR TABELAS
-- Paste no SQL Editor do Supabase
-- ============================================

-- Tabela: Transações (Despesas/Receitas)
CREATE TABLE IF NOT EXISTS public.transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  type TEXT NOT NULL CHECK (type IN ('expense', 'income')),
  description TEXT NOT NULL,
  category TEXT NOT NULL,
  amount DECIMAL(12, 2) NOT NULL,
  transaction_date DATE NOT NULL DEFAULT CURRENT_DATE,
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_transactions_user_date ON public.transactions(user_id, transaction_date DESC);
CREATE INDEX idx_transactions_category ON public.transactions(user_id, category);

-- Tabela: Metas de Poupança (Premium)
CREATE TABLE IF NOT EXISTS public.goals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  target_amount DECIMAL(12, 2) NOT NULL,
  current_amount DECIMAL(12, 2) DEFAULT 0,
  target_date DATE NOT NULL,
  status TEXT DEFAULT 'active' CHECK (status IN ('active', 'completed', 'abandoned')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_goals_user_status ON public.goals(user_id, status);

-- Tabela: Endividamentos (Pro/Premium)
CREATE TABLE IF NOT EXISTS public.debts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  debt_type TEXT NOT NULL CHECK (debt_type IN ('personal_loan', 'credit_card', 'other')),
  original_amount DECIMAL(12, 2) NOT NULL,
  remaining_amount DECIMAL(12, 2) NOT NULL,
  monthly_payment DECIMAL(12, 2),
  interest_rate DECIMAL(5, 2),
  start_date DATE NOT NULL,
  end_date DATE,
  status TEXT DEFAULT 'active' CHECK (status IN ('active', 'paid', 'cancelled')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_debts_user_status ON public.debts(user_id, status);

-- Tabela: Faturas de Cartão (Premium)
CREATE TABLE IF NOT EXISTS public.card_statements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  card_name TEXT NOT NULL,
  statement_date DATE NOT NULL,
  due_date DATE NOT NULL,
  total_amount DECIMAL(12, 2) NOT NULL,
  minimum_payment DECIMAL(12, 2),
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'partial', 'paid', 'overdue')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_card_statements_user_date ON public.card_statements(user_id, due_date DESC);

-- Tabela: Pagamentos Stripe
CREATE TABLE IF NOT EXISTS public.payment_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  stripe_session_id TEXT UNIQUE NOT NULL,
  stripe_customer_id TEXT,
  tier TEXT NOT NULL CHECK (tier IN ('sobra', 'sobra_pro', 'sobra_premium')),
  amount DECIMAL(10, 2) NOT NULL,
  currency TEXT DEFAULT 'BRL',
  status TEXT NOT NULL CHECK (status IN ('pending', 'succeeded', 'failed', 'canceled')),
  paid_at TIMESTAMP,
  expires_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  metadata JSONB
);

CREATE INDEX idx_payment_events_user ON public.payment_events(user_id);
CREATE INDEX idx_payment_events_status ON public.payment_events(status);

-- Tabela: Integração Open Finance
CREATE TABLE IF NOT EXISTS public.open_finance_sync (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  provider_id TEXT NOT NULL,
  account_id TEXT NOT NULL,
  last_sync_at TIMESTAMP,
  sync_status TEXT DEFAULT 'pending' CHECK (sync_status IN ('pending', 'syncing', 'success', 'failed')),
  error_message TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sync_user_status ON public.open_finance_sync(user_id, sync_status);

-- ✅ Script 1 completo!
```

**Próximo passo**: Rode o Script 2 (RLS Policies)

---

## 🔒 SCRIPT 2: Habilitar RLS e Criar Policies

```sql
-- ============================================
-- SCRIPT 2: ROW LEVEL SECURITY (RLS)
-- Paste no SQL Editor do Supabase
-- ============================================

-- ===== TRANSACTIONS =====
ALTER TABLE public.transactions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can see own transactions"
  ON public.transactions
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own transactions"
  ON public.transactions
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own transactions"
  ON public.transactions
  FOR UPDATE USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete own transactions"
  ON public.transactions
  FOR DELETE USING (auth.uid() = user_id);

-- ===== GOALS =====
ALTER TABLE public.goals ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can see own goals"
  ON public.goals
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own goals"
  ON public.goals
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own goals"
  ON public.goals
  FOR UPDATE USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete own goals"
  ON public.goals
  FOR DELETE USING (auth.uid() = user_id);

-- ===== DEBTS =====
ALTER TABLE public.debts ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can see own debts"
  ON public.debts
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own debts"
  ON public.debts
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own debts"
  ON public.debts
  FOR UPDATE USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete own debts"
  ON public.debts
  FOR DELETE USING (auth.uid() = user_id);

-- ===== CARD_STATEMENTS =====
ALTER TABLE public.card_statements ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can see own card statements"
  ON public.card_statements
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own card statements"
  ON public.card_statements
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own card statements"
  ON public.card_statements
  FOR UPDATE USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete own card statements"
  ON public.card_statements
  FOR DELETE USING (auth.uid() = user_id);

-- ===== PAYMENT_EVENTS =====
ALTER TABLE public.payment_events ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can see own payment events"
  ON public.payment_events
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own payment events"
  ON public.payment_events
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- ===== OPEN_FINANCE_SYNC =====
ALTER TABLE public.open_finance_sync ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can see own sync records"
  ON public.open_finance_sync
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own sync records"
  ON public.open_finance_sync
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own sync records"
  ON public.open_finance_sync
  FOR UPDATE USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

-- ✅ Script 2 completo!
-- Todas as tabelas têm RLS habilitado e policies criadas.
```

**Próximo passo**: Verifique no dashboard do Supabase se tudo foi criado.

---

## ✅ CHECKLIST PÓS-SETUP

No dashboard Supabase:

- [ ] Tabela `transactions` criada (clicar em Table Editor)
- [ ] Tabela `goals` criada
- [ ] Tabela `debts` criada
- [ ] Tabela `card_statements` criada
- [ ] Tabela `payment_events` criada
- [ ] Tabela `open_finance_sync` criada
- [ ] RLS habilitado em todas (ícone de lock deve aparecer)
- [ ] Policies criadas (clicar na tabela → Policies)

---

## 🧪 TESTE RÁPIDO

Para verificar que RLS está funcionando:

1. Vá para o SQL Editor do Supabase
2. Rode:

```sql
-- Você deve ver 0 linhas (porque não logado)
SELECT * FROM public.transactions;
```

3. Vá para "Authentication" → Create a test user
4. Anote o UUID do usuário
5. Rode novamente (ainda deve ser 0 porque a query não tem auth context)

Isso é esperado! Quando sua app fizer queries via Supabase SDK (com auth token), o RLS vai funcionar.

---

## 📝 Próximo passo

Rode o template Next.js! (veja arquivo TEMPLATE-NEXTJS.md)

