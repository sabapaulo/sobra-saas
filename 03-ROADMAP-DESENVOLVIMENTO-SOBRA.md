# SOBRA — ROADMAP DE DESENVOLVIMENTO

**Timeline total**: ~14–16 semanas | **Versões**: Sobra → Sobra Pro → Sobra Premium

---

## VISÃO GERAL (Timeline)

```
Semana  1-2: Setup, autenticação, primeira despesa
Semana  3-4: Dashboard básico + Stripe → MVP Sobra pronto
Semana  5-6: Endividamentos + simulação → Sobra Pro
Semana  7-8: Relatórios, PDF, email → Sobra Pro finalizado
Semana  9-10: Metas + animações → Sobra Premium em progresso
Semana 11-12: Cartões de crédito, Open Finance → Sobra Premium quase pronto
Semana 13-14: Testes, fixes, launch ready
Semana 15-16: Beta, feedback, ajustes finais
```

---

## FASE 0: PRÉ-DESENVOLVIMENTO (Semana 0)

**Objetivo**: Setup do ambiente, documentação, definições finais

### Tarefas

- [ ] Criar repositório GitHub (privado ou público)
- [ ] Setup Next.js 15 com TypeScript
- [ ] Setup Supabase projeto
  - [ ] PostgreSQL database initialized
  - [ ] Auth enabled
  - [ ] Storage configured
- [ ] Setup Stripe account + keys
- [ ] Setup Vercel para auto-deploy
- [ ] Criar figma design system (opcional, mas recomendado)
- [ ] Definir cores, fonts, spacing
- [ ] Criar matriz de testes (QA checklist)

### Entregas
- ✅ Repo com boilerplate pronto
- ✅ `.env.local` configurado (local development)
- ✅ Ambiente Supabase + Stripe testados

### Estimativa: **2–3 dias**

---

## FASE 1: MVP SOBRA (Semanas 1–4)

**Objetivo**: Lançar versão Sobra com autenticação, despesas e dashboard básico

### Sprint 1.1: Autenticação (Semana 1)

#### Tarefas Backend
- [ ] Setup Supabase Auth (email/password)
- [ ] POST /api/auth/register
- [ ] POST /api/auth/login
- [ ] POST /api/auth/logout
- [ ] GET /api/auth/me (get current user)
- [ ] Middleware auth verification
- [ ] JWT httpOnly cookie setup

#### Tarefas Frontend
- [ ] Auth context (React Context ou Zustand)
- [ ] Login page (email + password form)
- [ ] Register page (email + password + tier selector)
- [ ] Loading e error states
- [ ] Redirect logic (not logged in → /login)

#### Testes
- [ ] Register new user → JWT set
- [ ] Login with correct credentials → ✅
- [ ] Login with wrong password → ❌ error
- [ ] Logout → session cleared
- [ ] Refresh page → user still logged in (cookie)

#### Estimativa: **4–5 dias**

---

### Sprint 1.2: Banco de Dados + RLS (Semana 1)

#### Tarefas
- [ ] Run migrations (SQL files) para criar tabelas:
  - [ ] `finances.transactions`
  - [ ] `stripe.payment_events`
  - [ ] Índices criados
- [ ] Enable RLS em todas as tabelas
- [ ] Create RLS policies (SELECT, INSERT, UPDATE, DELETE)
- [ ] Test RLS: user A cannot see user B's data

#### Estimativa: **2–3 dias**

---

### Sprint 1.3: CRUD Despesas (Semana 2)

#### Backend
- [ ] GET /api/despesas
- [ ] POST /api/despesas
- [ ] PUT /api/despesas/:id
- [ ] DELETE /api/despesas/:id
- [ ] GET /api/despesas/stats (total por categoria)
- [ ] Input validation + error handling

#### Frontend
- [ ] Despesa form component (description, category, amount, date)
- [ ] Modal ou inline form
- [ ] Success/error toast notifications
- [ ] Despesa list (table ou cards)
- [ ] Delete confirmation
- [ ] Edit despesa functionality

#### Testes
- [ ] Create expense → appears in list ✅
- [ ] Edit expense → updated correctly ✅
- [ ] Delete expense → removed from list ✅
- [ ] RLS: cannot see other user's expenses ✅
- [ ] Categories filter working ✅

#### Estimativa: **5–6 dias**

---

### Sprint 1.4: Dashboard Básico (Semana 2–3)

#### Backend
- [ ] GET /api/despesas/stats → total_expense, by_category, balance
- [ ] Caching (Redis opcional) para stats se houver muitos dados

#### Frontend
- [ ] KPI cards (saldo mês, total despesas, etc)
- [ ] Gráfico pizza: despesas por categoria (Chart.js)
- [ ] Últimos lançamentos (últimas 5–10)
- [ ] Responsive layout
- [ ] Loading states

#### Estimativa: **4–5 dias**

---

### Sprint 1.5: Stripe Checkout (Semana 3–4)

#### Backend
- [ ] Stripe API integration
- [ ] POST /api/checkout → create checkout session
- [ ] POST /api/webhooks/stripe → handle events
  - [ ] checkout.session.completed
  - [ ] Update `stripe.payment_events` table
  - [ ] Set `status = 'succeeded'`
- [ ] Email confirmation (Resend)

#### Frontend
- [ ] Pricing page (mostrar Sobra com preço)
- [ ] "Checkout" button
- [ ] Redirect to Stripe hosted checkout
- [ ] Post-payment page (success / error)

#### Testes
- [ ] Complete checkout flow (test mode)
- [ ] Webhook received and processed ✅
- [ ] Email sent ✅
- [ ] Payment recorded in DB ✅
- [ ] User can access app after payment ✅

#### Estimativa: **5–6 dias**

---

### Sprint 1.6: Polish + Bugs (Semana 4)

- [ ] Responsividade (mobile + tablet)
- [ ] Acessibilidade (ARIA, contrast)
- [ ] Error boundaries
- [ ] 404 page
- [ ] Loading spinners em todas as requisições async
- [ ] Toast notifications (sucesso, erro, info)

#### Estimativa: **3–4 dias**

---

### **MARCO 1: MVP SOBRA PRONTO**

✅ Checklist Sobra:
- [ ] Login/Register funcional
- [ ] Criar, editar, deletar despesas
- [ ] Dashboard com gráfico
- [ ] Stripe checkout
- [ ] Deploy em staging (Vercel)
- [ ] Manual testing completo

---

## FASE 2: SOBRA PRO (Semanas 5–8)

**Objetivo**: Adicionar endividamentos e capacidade de crédito

### Sprint 2.1: Database para Endividamentos (Semana 5)

#### Tarefas
- [ ] Criar tabela `finances.debts`
- [ ] Enable RLS
- [ ] Criar índices
- [ ] Migrations versionadas (v002_add_debts.sql)

#### Estimativa: **1–2 dias**

---

### Sprint 2.2: CRUD Endividamentos (Semana 5–6)

#### Backend
- [ ] GET /api/endividamentos
- [ ] POST /api/endividamentos
- [ ] PUT /api/endividamentos/:id
- [ ] DELETE /api/endividamentos/:id
- [ ] GET /api/endividamentos/stats (total, by type)

#### Frontend
- [ ] Nova aba/página: Endividamentos
- [ ] Form: nome, tipo (empréstimo pessoal, outros), valor, parcelas, taxa
- [ ] List de endividamentos com status
- [ ] Edit + delete
- [ ] Status visual (ativo, pago, cancelado)

#### Estimativa: **5–6 dias**

---

### Sprint 2.3: Simulador de Crédito (Semana 6–7)

#### Backend
- [ ] GET /api/endividamentos/simulacao
  - Query: `?income=5000`
  - Response: `{ available_credit, max_debt_ratio, suggested_payment }`
  - Lógica: 
    - Renda mensal - despesas obrigatórias = capacidade de pagamento
    - Max debt = capacidade * 12 meses (ou configurável)

#### Frontend
- [ ] Componente: "Posso pedir emprestado?"
- [ ] Input: renda mensal
- [ ] Output: quanto posso pedir?
- [ ] Gráfico: renda vs despesas vs capacidade

#### Testes
- [ ] Simulação retorna valor correto ✅
- [ ] Lógica de juros aplicada ✅

#### Estimativa: **4–5 dias**

---

### Sprint 2.4: Notificações por Email (Semana 7)

#### Backend
- [ ] Setup Resend (email transacional)
- [ ] Templates de email (Handlebars)
  - [ ] Resumo mensal (gasto total, saldo)
  - [ ] Aviso: saldo negativo
  - [ ] Aviso: parcela vencimento próximo
- [ ] Email queue (Bull ou similar)

#### Testes
- [ ] Email enviado com sucesso ✅
- [ ] Template renderizado corretamente ✅

#### Estimativa: **3–4 dias**

---

### Sprint 2.5: Relatórios PDF (Semana 7–8)

#### Backend
- [ ] GET /api/relatorios/pdf
  - Query: `?month=01&year=2026`
  - Usar `puppeteer` ou `pdfkit` para gerar PDF
  - Incluir: gráficos, tabelas, sumário
- [ ] GET /api/relatorios/csv

#### Frontend
- [ ] Botão "Exportar PDF"
- [ ] Seletor de período
- [ ] Download automático

#### Estimativa: **4–5 dias**

---

### Sprint 2.6: Tier Gating + Mensagens Upsell (Semana 8)

#### Tarefas
- [ ] Middleware que verifica tier
  - Se tier = 'sobra' e tenta acessar /app/endividamentos → redirect /upsell-pro
- [ ] Página upsell (por que fazer upgrade?)
- [ ] Botão "Upgrade para Pro" → Stripe checkout

#### Estimativa: **2–3 dias**

---

### **MARCO 2: SOBRA PRO PRONTO**

✅ Checklist Sobra Pro:
- [ ] CRUD endividamentos
- [ ] Simulador de crédito
- [ ] Notificações por email
- [ ] Relatórios PDF/CSV
- [ ] Tier gating funcionando
- [ ] Manual testing completo

---

## FASE 3: SOBRA PREMIUM (Semanas 9–12)

**Objetivo**: Metas, cartões de crédito, Open Finance

### Sprint 3.1: Database Metas (Semana 9)

#### Tarefas
- [ ] Criar tabela `finances.goals`
- [ ] Enable RLS
- [ ] Índices

#### Estimativa: **1–2 dias**

---

### Sprint 3.2: CRUD Metas (Semana 9)

#### Backend
- [ ] GET /api/metas
- [ ] POST /api/metas
- [ ] PUT /api/metas/:id
- [ ] DELETE /api/metas/:id
- [ ] GET /api/metas/:id/progress (percent, monthly_target)

#### Frontend
- [ ] Nova aba: Metas
- [ ] Form: nome, valor objetivo, valor já guardado, data-alvo
- [ ] Goal card com plant animation (como protótipo)
- [ ] Edit + delete
- [ ] Progress bar visual

#### Testes
- [ ] Criar meta → aparece em lista ✅
- [ ] Cálculo de "guardar por mês" correto ✅
- [ ] Plant animation funciona ✅

#### Estimativa: **5–6 dias**

---

### Sprint 3.3: Plant Animation + UI Premium (Semana 10)

#### Tarefas
- [ ] Melhorar animação da planta (CSS/SVG)
- [ ] Efeitos: folhas crescendo conforme % de progresso
- [ ] Coin animation quando meta atingida
- [ ] Sounds (opcional): ding quando meta completa
- [ ] Dark mode (opcional) para Premium

#### Estimativa: **3–4 dias**

---

### Sprint 3.4: Database Cartões de Crédito (Semana 10)

#### Tarefas
- [ ] Criar tabela `finances.card_statements`
- [ ] Enable RLS
- [ ] Índices

#### Estimativa: **1–2 dias**

---

### Sprint 3.5: CRUD Cartões + Alertas (Semana 10–11)

#### Backend
- [ ] GET /api/cartoes
- [ ] POST /api/cartoes
- [ ] PUT /api/cartoes/:id
- [ ] DELETE /api/cartoes/:id
- [ ] GET /api/cartoes/alertas
  - Cartões com vencimento próximo (< 7 dias)
  - Cartões com atraso
  - Sugestões de pagamento

#### Frontend
- [ ] Nova aba: Cartões de Crédito
- [ ] Form: nome cartão, data vencimento, valor total, mínimo
- [ ] Card com info + status (verde=pago, amarelo=parcial, vermelho=atrasado)
- [ ] Seção de alertas destacada
- [ ] Email alert (integrado com Resend)

#### Testes
- [ ] Criar cartão → alertas aparecem ✅
- [ ] Email alerta enviado ✅
- [ ] Status calculado corretamente ✅

#### Estimativa: **6–7 dias**

---

### Sprint 3.6: Integração Open Finance (Semana 11–12)

#### Backend
- [ ] Setup Pluggy (ou alternativa)
- [ ] POST /api/integracao/pluggy/auth → retorna auth_url
- [ ] POST /api/integracao/pluggy/callback → sync transactions
- [ ] Cron job: sincronizar a cada X horas
- [ ] Error handling + retry logic

#### Frontend
- [ ] Nova seção em Settings: "Conectar banco"
- [ ] Botão "Autorizar com Pluggy"
- [ ] Feedback visual: "Sincronizando..."
- [ ] Mensagem de sucesso: "Conectado! Importando dados..."

#### Testes
- [ ] Fluxo completo de autenticação Pluggy ✅
- [ ] Transações importadas para `finances.transactions` ✅
- [ ] Categorização automática funcionando ✅

#### Estimativa: **6–7 dias**

---

### Sprint 3.7: Dashboard Premium Avançado (Semana 12)

#### Tarefas
- [ ] Novos gráficos:
  - [ ] Progresso de metas (barras)
  - [ ] Saldo acumulado (linha)
  - [ ] Patrimônio vs dívidas (radar ou waterfall)
- [ ] Widgets de alertas
- [ ] Recomendações AI (opcional): "Você deveria aumentar a poupança"

#### Estimativa: **4–5 dias**

---

### **MARCO 3: SOBRA PREMIUM PRONTO**

✅ Checklist Sobra Premium:
- [ ] CRUD metas com animação
- [ ] CRUD cartões + alertas
- [ ] Open Finance integration
- [ ] Dashboard avançado
- [ ] Tier gating Premium funcional
- [ ] Manual testing completo

---

## FASE 4: TESTES, BUGS E FINALIZAÇÃO (Semanas 13–14)

### Sprint 4.1: QA Completo

#### Testes Funcionais
- [ ] Login/Register (todos os tiers)
- [ ] CRUD completo (despesas, metas, endividamentos, cartões)
- [ ] Stripe checkout (test + live)
- [ ] Webhooks Stripe
- [ ] Tier gating correto
- [ ] Relatórios PDF/CSV
- [ ] Emails
- [ ] Open Finance (se Premium)

#### Testes de Performance
- [ ] Load time dashboard < 2s
- [ ] Gráficos renderizam sem lag
- [ ] Sync Open Finance não bloqueia UI

#### Testes de Segurança
- [ ] RLS policies testadas
- [ ] XSS prevention
- [ ] CSRF tokens
- [ ] Rate limiting em auth routes

#### Testes de Responsividade
- [ ] Mobile (375px, 768px, 1024px, 1440px)
- [ ] Tela em rotação (landscape/portrait)

#### Estimativa: **5–6 dias**

---

### Sprint 4.2: Correção de Bugs

- [ ] Triagem de bugs encontrados
- [ ] Priorização (critical, high, medium, low)
- [ ] Fixes + re-testing

#### Estimativa: **3–4 dias**

---

### Sprint 4.3: Documentação + Handoff

- [ ] README.md (como rodas localmente)
- [ ] Guia de deploy (Vercel + Supabase)
- [ ] Documentação da API
- [ ] Troubleshooting
- [ ] Runbook: o que fazer se quebrar

#### Estimativa: **2 dias**

---

## FASE 5: BETA E LANÇAMENTO (Semanas 15–16)

### Sprint 5.1: Beta Fechado (Semana 15)

#### Tarefas
- [ ] Convidar 20–30 early adopters
- [ ] Formulário de feedback
- [ ] Monitoramento de erros (Sentry, LogRocket)
- [ ] Coleta de métricas (analytics)

#### Estimativa: **1 semana**

---

### Sprint 5.2: Ajustes Pós-Beta (Semana 15–16)

- [ ] Bugs críticos (deploy hotfixes)
- [ ] UX improvements baseado em feedback
- [ ] Performance tweaks

#### Estimativa: **3–4 dias**

---

### Sprint 5.3: Lançamento (Semana 16)

#### Tarefas
- [ ] Anunciar no site
- [ ] Email para waitlist
- [ ] Posts em redes sociais
- [ ] Monitoramento de erros (primeiras horas)
- [ ] Suporte ativo

---

## RESUMO DO CRONOGRAMA

| **Fase** | **Semanas** | **Entrega** | **Status** |
|---|---|---|---|
| **Fase 0** | 0 (pré) | Setup completo | Pré-dev |
| **Fase 1: Sobra** | 1–4 | MVP com Stripe | ⏳ |
| **Fase 2: Sobra Pro** | 5–8 | Endividamentos + PDF | ⏳ |
| **Fase 3: Sobra Premium** | 9–12 | Metas + Cartões + Open Finance | ⏳ |
| **Fase 4: QA & Fixes** | 13–14 | Production ready | ⏳ |
| **Fase 5: Beta & Launch** | 15–16 | Live! 🎉 | ⏳ |

---

## DEPENDÊNCIAS CRÍTICAS

```
Fase 1 (Sobra)
├─ Supabase setup ✓
├─ Stripe keys ✓
├─ Next.js boilerplate ✓
└─ → Release MVP

Fase 2 (Sobra Pro)
├─ Fase 1 completa ✓
├─ Database migrations ✓
└─ → Release Pro

Fase 3 (Sobra Premium)
├─ Fase 2 completa ✓
├─ Pluggy integration ✓
└─ → Release Premium

Fase 4 (QA)
├─ Fase 3 completa ✓
└─ → Deploy staging

Fase 5 (Beta)
├─ Fase 4 completa ✓
└─ → Deploy production
```

---

## VELOCITY & BUFFER

- **Semanas de desenvolvimento**: 14 (Fases 1–4)
- **Buffer**: ~2 semanas (Fases 5 + contingência)
- **Total**: 16 semanas (~4 meses)

Se houver atrasos:
- Slip Phase 5 (beta) por 1–2 semanas
- Não slip Fases 1–4 (críticas)

---

## DEFINIÇÃO DE PRONTO ("Definition of Done")

Cada sprint termina quando:

✅ Código escrito e revisado
✅ Testes unitários passando (80%+ coverage)
✅ Testes de integração passando
✅ Zero bugs críticos
✅ Documentação atualizada
✅ Deployed em staging
✅ Manual testing aprovado
✅ PR mergido para main

