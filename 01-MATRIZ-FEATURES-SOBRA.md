# SOBRA — MATRIZ DE FEATURES POR TIER

**Modelo de negócio**: Pagamento único (não recorrente) | 1 usuário por licença | Login pessoal

---

## 1. VISÃO GERAL POR TIER

| **Feature** | **Sobra** | **Sobra Pro** | **Sobra Premium** |
|---|:---:|:---:|:---:|
| **Controle de Gastos** | ✅ | ✅ | ✅ |
| **Dashboard básico** | ✅ | ✅ | ✅ |
| **Categorização de despesas** | ✅ | ✅ | ✅ |
| **Gráficos simples** | ✅ | ✅ | ✅ |
| **Relatórios PDF** | ❌ | ✅ | ✅ |
| **Simulador de metas** | ❌ | ❌ | ✅ |
| **Controle de endividamentos** | ❌ | ✅ | ✅ |
| **Liberação de endividamentos** | ❌ | ✅ | ✅ |
| **Controle de dívidas com cartões** | ❌ | ❌ | ✅ |
| **Bônus controle de endividamentos** | ❌ | ❌ | ✅ |
| **Notificações/alertas** | ❌ | ✅ | ✅ |
| **Integração Open Finance** | ❌ | ❌ | ✅ |
| **Exportação de dados** | ❌ | ✅ | ✅ |
| **Backup automático** | ✅ | ✅ | ✅ |

---

## 2. DETALHAMENTO POR MÓDULO

### **2.1 — CONTROLE DE GASTOS (Todos os tiers)**

**Funcionalidades**:
- Lançamento manual de despesas/receitas
- Categorização em 6 categorias padrão (Moradia, Alimentação, Transporte, Lazer, Saúde, Outros)
- Edição e exclusão de lançamentos
- Visualização de saldo do mês
- Filtro por período (mês, ano custom)

**Telas envolvidas**:
- Login/cadastro (1 usuário)
- Dashboard com KPIs
- Tela de lançamentos (nova despesa)
- Listagem de despesas por período

**Dados salvos**:
- Usuário (email, senha, perfil)
- Despesas (id, descrição, categoria, valor, data)
- Receitas (opcional nesta versão)

---

### **2.2 — DASHBOARDS E GRÁFICOS**

#### **Sobra** (básico)
- Gráfico pizza: gastos por categoria (mês atual)
- Card com saldo do mês
- Listagem dos últimos 5 lançamentos
- Total por categoria

#### **Sobra Pro** (intermediário)
- Tudo do Sobra +
- Gráfico linha: tendência mensal de gastos (últimos 3–6 meses)
- Comparação: mês anterior vs mês atual
- Previsão simples: se continuar gastando assim, quantos dias de renda tem?

#### **Sobra Premium** (avançado)
- Tudo do Pro +
- Gráfico: evolução do saldo acumulado (reserva)
- Gráfico: progresso das metas (barras empilhadas)
- Visão de dívidas vs patrimônio (balanço visual)

---

### **2.3 — SIMULADOR DE METAS (Premium apenas)**

**Funcionalidades**:
- Criar meta com nome, valor objetivo, data-alvo, já guardado
- Cálculo automático: quanto guardar por mês?
- Progresso visual com plant animada (como no protótipo)
- Histórico de metas completadas/ativas
- Ajuste em tempo real conforme despesas mudam

**Dados salvos**:
- Metas (id, usuário, nome, valor_objetivo, valor_guardado, data_prazo, status)
- Progresso histórico (para calcular quanto já foi guardado)

---

### **2.4 — ENDIVIDAMENTOS (Pro + Premium)**

#### **Sobra Pro**
- **Liberação de endividamentos**: 
  - Simular se a pessoa pode se endividar (ex: tomar empréstimo pessoal)
  - Cálculo: renda mensal — despesas obrigatórias = capacidade de pagamento
  - Mostrar quanto pode pegar emprestado sem quebrar o orçamento

#### **Sobra Premium**
- Tudo do Pro +
- **Controle de endividamentos avançado**: registrar empréstimos em andamento
- **Controle de dívidas com cartões**:
  - Registrar faturas de cartão de crédito
  - Data de vencimento, valor mínimo, valor total
  - Simulador: se pagar só o mínimo, quando acaba?
  - Alertas de datas de vencimento próximas
- **Bônus de controle**: sugestões de renegociação, análise de juros

**Dados salvos**:
- Empréstimos (id, usuário, valor, parcelas, juros, data_início, data_fim)
- Faturas de cartão (id, usuário, cartão_nome, valor_total, data_vencimento, status_pago)
- Histórico de pagamentos

---

### **2.5 — NOTIFICAÇÕES E ALERTAS (Pro + Premium)**

**Pro**:
- Email: resumo mensal (gasto total, saldo)
- Email: aviso se saldo ficar negativo

**Premium**:
- Email + SMS (opcional): lembrete de vencimento de cartão
- Email: alerta de meta próxima de ser atingida
- In-app: notificação de endividamento alto

---

### **2.6 — EXPORTAÇÃO E RELATÓRIOS (Pro + Premium)**

**Pro**:
- Exportar despesas do mês em PDF simples
- CSV dos lançamentos

**Premium**:
- Relatório completo (despesas + metas + dívidas)
- Gráficos exportados em PDF
- Sumário executivo (texto)

---

### **2.7 — INTEGRAÇÃO OPEN FINANCE (Premium apenas)**

**Funcionalidades**:
- Conectar conta bancária (via Pluggy ou similar)
- Importar automaticamente despesas de débito/crédito
- Pré-classificar em categorias por padrão
- Sincronização mensal ou semanal

**Dados salvos**:
- Token de integração (seguro, criptografado)
- Sincronização log

---

## 3. MATRIZ DE ACESSO TÉCNICO (RLS Policies)

```
auth.users
├── 1 usuário = 1 licença (user_id único por email)
│
finances_transactions (despesas/receitas)
├── RLS: user_id = auth.user_id (cada um vê só seu)
│
goals (metas)
├── RLS: user_id = auth.user_id (Premium apenas)
│
debts (endividamentos/cartões)
├── RLS: user_id = auth.user_id (Pro/Premium)
│
subscriptions (histórico de pagamento único)
├── stripe_id, user_id, tier (Sobra/Pro/Premium)
├── paid_at, expires_at (se usar expiração)
```

---

## 4. DIFERENCIAIS VISUAIS POR TIER

### **Sobra** (Simples, leve, direto)
- Sidebar mínima (apenas Dashboard e Despesas)
- Cores suaves (beige/verde)
- Sem ícones complexos

### **Sobra Pro** (Intermediário, com mais ferramentas)
- Sidebar expandida (Dashboard, Despesas, Endividamentos, Relatórios)
- Cores um pouco mais saturadas
- Gráficos com linha de tempo

### **Sobra Premium** (Completo, premium)
- Sidebar completa (Dashboard, Despesas, Metas, Endividamentos, Dívidas, Relatórios, Integrações)
- Cores ricas e diferenciadas por módulo
- Animações suaves (plantas, progresso)
- Mais informações em dashboard

---

## 5. PREÇOS SUGERIDOS (ajustar conforme mercado)

| **Tier** | **Preço único** | **Público-alvo** |
|---|---|---|
| **Sobra** | R$ 27–47 | Pessoas que querem rastrear gastos simples |
| **Sobra Pro** | R$ 97–147 | Autônomos/freelancers com renda variável e dívidas |
| **Sobra Premium** | R$ 247–347 | Quem quer planejar, pagar dívidas e ter reserva |

---

## 6. ROADMAP DE IMPLEMENTAÇÃO (Fases)

**Fase 1** (Semanas 1–4): MVP Sobra
- Login/cadastro
- Tela de despesas
- Dashboard básico
- Integração Stripe (checkout simples)

**Fase 2** (Semanas 5–8): Sobra Pro
- Módulo de endividamentos
- Liberação de crédito (simulador)
- Relatório PDF
- Notificações por email

**Fase 3** (Semanas 9–12): Sobra Premium
- Simulador de metas
- Controle de cartões de crédito
- Integração Open Finance
- Bônus avançados

---

## 7. CHECKLIST DE FEATURES CRÍTICAS

- [ ] Autenticação segura (1 usuário por email)
- [ ] Criptografia de dados sensíveis (cartões, endividamentos)
- [ ] LGPD compliance (política de privacidade, exclusão de dados)
- [ ] Backup automático diário
- [ ] Webhook Stripe (confirmação de pagamento)
- [ ] Rate limiting (evitar spam de requisições)
- [ ] Testes E2E (login → despesa → checkout)

