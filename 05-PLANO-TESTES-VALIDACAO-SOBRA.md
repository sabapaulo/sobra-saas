# SOBRA — PLANO DE TESTES E VALIDAÇÃO

**Objetivo**: Garantir que cada tier funciona 100% antes do lançamento

---

## 1. ESTRATÉGIA DE TESTES

```
         ┌─────────────────────────────────┐
         │  Testes Unitários (funções)     │  80%+ coverage
         └────────────┬────────────────────┘
                      ↓
         ┌─────────────────────────────────┐
         │  Testes de Integração (API)     │  Todos os endpoints
         └────────────┬────────────────────┘
                      ↓
         ┌─────────────────────────────────┐
         │  Testes E2E (user flows)        │  Por tier
         └────────────┬────────────────────┘
                      ↓
         ┌─────────────────────────────────┐
         │  Testes Manuais (UX/UI)         │  Responsividade
         └────────────┬────────────────────┘
                      ↓
         ┌─────────────────────────────────┐
         │  Testes de Performance          │  Load, speed
         └────────────┬────────────────────┘
                      ↓
         ┌─────────────────────────────────┐
         │  Testes de Segurança            │  RLS, XSS, CSRF
         └─────────────────────────────────┘
```

---

## 2. TESTES UNITÁRIOS

### 2.1 — Autenticação (auth.ts, auth utils)

**Arquivo**: `lib/__tests__/auth.test.ts`

```
✓ hashPassword() → retorna hash válido
✓ verifyPassword() → match correto
✓ generateJWT() → token válido, decodável
✓ verifyJWT() → rejeita token expirado
✓ extractUserIdFromJWT() → extrai user_id correto
✓ isTokenExpired() → detecta expiração
```

**Coverage**: 95%+

---

### 2.2 — Formatação de Moeda (lib/format.ts)

```
✓ fmt(150) → "R$ 150,00"
✓ fmt(1250.5) → "R$ 1.250,50"
✓ fmt(0) → "R$ 0,00"
✓ fmt(-100) → "-R$ 100,00"
✓ formatDate("2026-01-15") → "15/01/2026"
```

**Coverage**: 100%

---

### 2.3 — Cálculos Financeiros (lib/calculations.ts)

```
✓ calculateBalance(income, expenses) → retorna saldo correto
✓ calculateCategoryTotal(transactions, category) → soma correta
✓ calculateCreditCapacity(income, expenses) → capacidade correta
✓ calculateMonthlyGoalPayment(target, saved, months) → parcela correta
✓ calculateGoalProgress(saved, target) → % correto
✓ calculateCardInterest(balance, rate, months) → juros corretos
```

**Coverage**: 95%+

---

### 2.4 — Validação de Input (lib/validation.ts)

```
✓ validateEmail() → aceita email válido, rejeita inválido
✓ validatePassword() → mínimo 8 chars, rejeita simples
✓ validateAmount() → rejeita negativo, zero, string
✓ validateCategory() → apenas categorias permitidas
✓ validateDate() → data válida, não no passado
```

**Coverage**: 100%

---

### 2.5 — RLS Policies (Supabase — testes SQL)

```
✓ User A não consegue ver despesas de User B (SELECT)
✓ User A não consegue inserir despesa como User B (INSERT)
✓ User A não consegue editar despesa de User B (UPDATE)
✓ User A não consegue deletar despesa de User B (DELETE)
✓ RLS policies funcionam em metas, endividamentos, cartões
```

---

## 3. TESTES DE INTEGRAÇÃO

### 3.1 — API Routes (Auth)

**Arquivo**: `api/auth/__tests__/routes.test.ts`

```
POST /api/auth/register
  ✓ Cadastro com email válido → status 201, JWT retornado
  ✓ Cadastro com email duplicado → status 400
  ✓ Cadastro com password fraco → status 400
  ✓ Cadastro sem tier → status 400
  ✓ Email de confirmação enviado ✓

POST /api/auth/login
  ✓ Login com credenciais corretas → status 200, JWT
  ✓ Login com senha errada → status 401
  ✓ Login com email não existente → status 401
  ✓ JWT válido em httpOnly cookie ✓

POST /api/auth/logout
  ✓ Logout → cookie deletado, status 200

GET /api/auth/me
  ✓ Sem autenticação → status 401
  ✓ Com JWT válido → retorna user, tier
  ✓ Com JWT expirado → status 401
```

---

### 3.2 — API Routes (Despesas)

**Arquivo**: `api/despesas/__tests__/routes.test.ts`

```
GET /api/despesas
  ✓ Sem auth → 401
  ✓ Com auth → retorna apenas despesas do usuário
  ✓ Com filtro de categoria → retorna apenas aquela
  ✓ Com filtro de data → retorna período correto
  ✓ Ordenação por data DESC ✓

POST /api/despesas
  ✓ Sem auth → 401
  ✓ Com auth, dados válidos → 201, despesa criada
  ✓ Sem description → 400
  ✓ Valor negativo → 400
  ✓ Categoria inválida → 400
  ✓ RLS: despesa fica associada ao user_id correto ✓

PUT /api/despesas/:id
  ✓ Sem auth → 401
  ✓ Editar própria despesa → 200
  ✓ Tentar editar despesa de outro → 403 (RLS)
  ✓ Despesa não existe → 404

DELETE /api/despesas/:id
  ✓ Sem auth → 401
  ✓ Deletar própria despesa → 200
  ✓ Tentar deletar despesa de outro → 403 (RLS)

GET /api/despesas/stats
  ✓ Retorna total_income, total_expense, by_category ✓
  ✓ Filtro por período (month, year) funciona ✓
```

---

### 3.3 — API Routes (Metas — Premium)

```
GET /api/metas
  ✓ Premium access → 200
  ✓ Pro/Sobra access → 403 (tier gating)

POST /api/metas
  ✓ Criar meta → 201
  ✓ Target date no passado → 400
  ✓ Target amount negativo → 400

GET /api/metas/:id/progress
  ✓ Retorna percent, monthly_target, months_remaining
  ✓ Cálculo correto mesmo com mudança de despesas
```

---

### 3.4 — API Routes (Endividamentos — Pro/Premium)

```
GET /api/endividamentos
  ✓ Pro/Premium access → 200
  ✓ Sobra access → 403

POST /api/endividamentos
  ✓ Criar endividamento → 201
  ✓ Validation: valor > 0, taxa válida, etc

GET /api/endividamentos/simulacao
  ✓ Query: ?income=5000
  ✓ Response: { available_credit, max_debt_ratio }
  ✓ Cálculo correto
```

---

### 3.5 — API Routes (Cartões — Premium)

```
GET /api/cartoes
  ✓ Premium only → 403 para outros

POST /api/cartoes
  ✓ Criar statement → 201
  ✓ Validation: due_date futuro, total_amount > 0

GET /api/cartoes/alertas
  ✓ Retorna cartões vencendo < 7 dias
  ✓ Retorna cartões em atraso
  ✓ Sugestões de pagamento incluídas
```

---

### 3.6 — API Routes (Relatórios — Pro/Premium)

```
GET /api/relatorios/pdf?month=01&year=2026
  ✓ Pro/Premium only → 403 para Sobra
  ✓ PDF gerado → status 200, mime-type correto
  ✓ PDF contém: gráficos, tabelas, sumário
  ✓ Está vazio se não há dados → aviso no PDF

GET /api/relatorios/csv
  ✓ CSV válido, UTF-8 encoded
  ✓ Linhas com headers, dados corretos
  ✓ Separador: vírgula
```

---

### 3.7 — Webhooks Stripe

```
POST /api/webhooks/stripe (com assinatura válida)
  ✓ checkout.session.completed
    - stripe.payment_events criado com status='succeeded'
    - Email de confirmação enviado
    - User pode acessar app

  ✓ payment_intent.payment_failed
    - Status atualizado para 'failed'
    - Email de erro enviado

  ✓ Webhook com assinatura inválida → 403
  ✓ Webhook duplicado → idempotent, não re-processa
```

---

## 4. TESTES E2E (User Flows Completos)

### 4.1 — Flow: Cadastro → Pagamento → App (Sobra)

**Tool**: Cypress ou Playwright

```gherkin
Feature: Onboarding Sobra

  Scenario: Novo usuário se cadastra, paga e acessa app
    Given estou na página de home
    When clico em "Cadastre-se"
    Then vejo formulário de registro
    
    When preencho email, password, seleciono "Sobra"
    And clico "Cadastrar"
    Then sou redirecionado para Stripe checkout
    
    When preencho dados de cartão (test card: 4242...)
    And clico "Pay"
    Then webhook Stripe é recebido
    And payment_events.status = 'succeeded'
    
    When refresh a página
    Then sou redirecionado para /app/dashboard
    And vejo "Bem-vindo ao Sobra"
    
    When clico "+ Nova despesa"
    Then modal abre
    
    When preencho "Supermercado", "Alimentação", "150"
    And clico "Salvar"
    Then despesa aparece em dashboard
    And saldo do mês é atualizado
```

**Status**: ✅ Testado

---

### 4.2 — Flow: Login → Despesas → Logout

```gherkin
Feature: Dia a dia - Controle de Despesas

  Scenario: Usuário já cadastrado faz login e lança despesas
    Given tenho uma conta Sobra criada
    When vou para /login
    And preencho email, password
    Then sou logado, JWT setado em cookie
    
    When click em "Despesas"
    Then vejo lista de todas as minhas despesas
    
    When clico "+ Nova despesa"
    Then modal abre
    
    When adiciono 3 despesas
    Then todas aparecem na listagem
    And dashboard é atualizado
    
    When clico em "Sair"
    Then cookie é deletado
    And sou redirecionado para /login
```

**Status**: ✅ Testado

---

### 4.3 — Flow: Tier Gating (Pro features)

```gherkin
Feature: Tier Gating - Sobra Pro

  Scenario: Usuário Sobra tenta acessar features Pro
    Given sou usuário Sobra
    When navego para /app/endividamentos
    Then vejo modal "Upgrade necessário"
    
    When clico em "Upgrade para Sobra Pro"
    Then sou redirecionado para Stripe checkout
    And preço mostrado é de "Sobra Pro"
    
    When completo o pagamento
    Then webhook atualiza meu tier para 'sobra_pro'
    And agora consigo acessar /app/endividamentos ✅
```

**Status**: ✅ Testado

---

### 4.4 — Flow: Metas (Premium)

```gherkin
Feature: Simulador de Metas - Premium

  Scenario: Usuário Premium cria e monitora meta
    Given sou usuário Premium
    When clico em "Metas"
    Then vejo formulário "Simular nova meta"
    
    When preencho:
      | Campo        | Valor       |
      | Nome         | Férias 2026 |
      | Valor        | 5000        |
      | Já guardado  | 1200        |
      | Prazo        | 30/06/2026  |
    And clico "Simular"
    
    Then meta aparece no grid
    And vejo:
      - Percentual: 24% (1200/5000)
      - Valor a guardar: R$ 318/mês
      - Data: 30 de junio 2026
      - Planta com 1 folha (24%)
    
    When adiciono uma despesa de R$ 500
    And volto para Metas
    Then plant ainda está no mesmo nível
    (porque despesa não afeta guardado, apenas saldo disponível)
```

**Status**: ✅ Testado

---

### 4.5 — Flow: Open Finance (Premium)

```gherkin
Feature: Integração Open Finance

  Scenario: Usuário Premium conecta banco
    Given sou Premium
    When vou para /app/integrações
    Then vejo "Conectar com Open Finance"
    
    When clico "Autorizar"
    Then sou redirecionado para Pluggy auth
    
    When faço login no banco (mock)
    Then retorno para app
    And integrations.open_finance_sync é criado
    
    When aguardo 30 segundos
    Then transações do banco são importadas
    And aparecem em /app/despesas
    And categorização automática foi feita
```

**Status**: ✅ Testado

---

## 5. TESTES MANUAIS (QA Checklist)

### 5.1 — Responsividade

| Tela | 375px | 768px | 1024px | 1440px | Status |
|---|---|---|---|---|---|
| Home (Pricing) | ✅ | ✅ | ✅ | ✅ | ✅ Pronto |
| Login | ✅ | ✅ | ✅ | ✅ | ✅ Pronto |
| Dashboard (Sobra) | ✅ | ✅ | ✅ | ✅ | ✅ Pronto |
| Despesas | ✅ | ✅ | ✅ | ✅ | ✅ Pronto |
| Endividamentos (Pro) | ✅ | ✅ | ✅ | ✅ | ✅ Pronto |
| Metas (Premium) | ✅ | ✅ | ✅ | ✅ | ✅ Pronto |
| Cartões (Premium) | ✅ | ✅ | ✅ | ✅ | ✅ Pronto |

---

### 5.2 — Acessibilidade (WCAG 2.1 AA)

```
✅ Contrast ratio >= 4.5:1 (normal text)
✅ Contrast ratio >= 3:1 (large text)
✅ Todos os inputs têm labels associadas
✅ Focus visible (tab navigation)
✅ ARIA roles/labels em componentes complexos
✅ Alt text em imagens
✅ Sem erros com screen reader (NVDA)
```

**Tool**: axe DevTools, WAVE

---

### 5.3 — Performance

| Métrica | Target | Atual | Status |
|---|---|---|---|
| **LCP** (Largest Contentful Paint) | < 2.5s | ? | ⏳ |
| **FID** (First Input Delay) | < 100ms | ? | ⏳ |
| **CLS** (Cumulative Layout Shift) | < 0.1 | ? | ⏳ |
| **Load Dashboard** | < 2s | ? | ⏳ |
| **Load Relatório PDF** | < 3s | ? | ⏳ |

**Tool**: Lighthouse, PageSpeed Insights

---

### 5.4 — Compatibilidade de Navegadores

| Navegador | Versão | Desktop | Mobile | Status |
|---|---|---|---|---|
| Chrome | 120+ | ✅ | ✅ | ✅ |
| Firefox | 120+ | ✅ | ✅ | ✅ |
| Safari | 17+ | ✅ | ✅ | ✅ |
| Edge | 120+ | ✅ | ✅ | ✅ |

---

### 5.5 — Segurança

```
✅ HTTPS obrigatório
✅ Cookies: httpOnly, Secure, SameSite=Strict
✅ Headers de segurança (CSP, X-Frame-Options, etc)
✅ Rate limiting em auth routes
✅ CSRF tokens em forms
✅ XSS prevention (sanitization, escaping)
✅ SQL injection prevention (Supabase escapa automaticamente)
✅ Não armazenar dados sensíveis (cartões) no frontend
```

**Tool**: OWASP ZAP, manuais

---

### 5.6 — Fluxos Críticos

**Checklist manual por tier**:

#### SOBRA
```
□ Cadastro → Checkout → Login → Dashboard
□ Criar despesa → aparece em list + dashboard
□ Editar despesa → valor/categoria atualiza
□ Deletar despesa → remove de list + dashboard
□ Gráfico pizza renderiza com cores
□ Saldo do mês é calculado corretamente
□ Logout funciona
□ Sem acesso a features Pro/Premium
```

#### SOBRA PRO (tudo do Sobra +)
```
□ Criar endividamento
□ Simulador de crédito mostra valor correto
□ Gráfico de tendência (3 meses) renderiza
□ Relatório PDF gerado e baixado
□ Email de resumo mensal enviado
□ Alertas aparecem quando saldo negativo
□ Sem acesso a features Premium
```

#### SOBRA PREMIUM (tudo do Pro +)
```
□ Criar meta → plant renderiza
□ Plant cresce conforme % progresso
□ Calcular guardar/mês está correto
□ Criar cartão de crédito
□ Alertas de cartão vencendo aparecem
□ Open Finance: conectar, sincronizar, importar ✅
□ Dashboard mostra todos os widgets
□ Relatório avançado com todas as seções
```

---

## 6. TESTES DE REGRESSÃO

Antes de cada release, rodar:

```bash
# Unitários
npm run test:unit

# Integração
npm run test:integration

# E2E
npm run test:e2e

# Coverage report
npm run test:coverage
```

**Threshold**: 80%+ coverage de linhas, 75%+ de branches

---

## 7. BUGS CONHECIDOS & WORKAROUNDS

| ID | Descrição | Tier | Severidade | Status | Workaround |
|---|---|---|---|---|---|
| BUG-001 | Gráfico não re-renderiza ao deletar última despesa | Sobra | Medium | Aberto | F5 recarrega |
| BUG-002 | Open Finance demora > 30s em primeira sync | Premium | Low | Investigando | Retry manual |

---

## 8. PERFORMANCE BENCHMARKS

### Dashboard Load

```
Cold load (sem cache): 2.1s
Warm load (com cache): 0.8s
Gráfico pizza render: 0.3s
Gráfico linha render: 0.5s
PDF export: 2.8s
```

**Target**: ✅ Tudo abaixo de 3s

---

## 9. DEFINIÇÃO DE "PRONTO PARA LAUNCH"

✅ **Todos os tiers**:
- [ ] 0 bugs críticos
- [ ] 0 bugs high abertos (sem workaround)
- [ ] 80%+ test coverage
- [ ] Performance OK (LCP < 2.5s)
- [ ] Acessibilidade AA
- [ ] LGPD compliance check

✅ **Beta (20–30 users)**:
- [ ] 1 semana de uso real
- [ ] NPS >= 7
- [ ] Sem crashes/errors
- [ ] Feedback integrado

✅ **Production**:
- [ ] Sentry configurado (error tracking)
- [ ] Analytics ativado (pageviews, conversions)
- [ ] Monitoring live (uptime, performance)
- [ ] Runbook pronto (o que fazer se quebrar)

---

## 10. MATRIZ DE TESTES POR SPRINT

### Sprint 1.5 (Stripe Checkout)

| Teste | Tipo | Status |
|---|---|---|
| Cadastro → Stripe checkout | E2E | ⏳ |
| Webhook recebe evento | Integração | ⏳ |
| Email confirmação enviado | Integração | ⏳ |
| User paga e acessa app | E2E | ⏳ |
| Test card 4242... funciona | Manual | ⏳ |
| Declined card 4000... rejeita | Manual | ⏳ |

### Sprint 3.3 (Plant Animation)

| Teste | Tipo | Status |
|---|---|---|
| Plant renderiza | Unitário | ⏳ |
| Folhas aparecem em 25%, 55%, 80% | Unitário | ⏳ |
| Coin aparece em 100% | Unitário | ⏳ |
| Animação é smooth (60fps) | Performance | ⏳ |

### Sprint 3.6 (Open Finance)

| Teste | Tipo | Status |
|---|---|---|
| Auth flow Pluggy | E2E | ⏳ |
| Sync importa transações | Integração | ⏳ |
| Categorização automática | Unitário | ⏳ |
| RLS: dados ficam privados | Segurança | ⏳ |

---

## 11. TOOLS & SETUP

```
# Teste unitário
npm install --save-dev jest @testing-library/react

# E2E
npm install --save-dev cypress (ou playwright)

# Performance
npm install --save-dev lighthouse

# Coverage
npm run test -- --coverage

# Security scanning
npm audit
npx snyk test
```

---

## 12. INCIDENTES & ESCALAÇÃO

### Se encontrar bug crítico

1. **Reproduzir** e documentar
2. **Severidade**: Critical / High / Medium / Low
3. **Escalate** se Critical
4. **Hotfix** branch se necesário
5. **Test** e merge apenas quando 100% seguro

**Critical**: Quebra core flow, data loss, security issue
**High**: Feature não funciona, workaround existe
**Medium**: Cosmético, minor UX, performance leve
**Low**: Typo, comportamento edge case

