# SOBRA — WIREFRAMES POR TIER

Descrição visual das diferenças de layout, navegação e componentes entre os três tiers.

---

## 1. NAVEGAÇÃO LATERAL (SIDEBAR) — Comparação

### SOBRA (Básico)

```
┌─────────────────────────────────────────┐
│                                         │
│   Sobra         [SaaS]                  │
│   ────────────────────────────────────  │
│                                         │
│   🏠  Painel                            │
│   💰  Despesas                          │
│                                         │
│   ────────────────────────────────────  │
│   Versão Sobra                          │
│   Pagamento único                       │
│                                         │
└─────────────────────────────────────────┘
```

### SOBRA PRO (Intermediário)

```
┌─────────────────────────────────────────┐
│                                         │
│   Sobra Pro     [SaaS]                  │
│   ────────────────────────────────────  │
│                                         │
│   🏠  Painel                            │
│   💰  Despesas                          │
│   💳  Endividamentos                    │
│   📊  Relatórios                        │
│                                         │
│   ────────────────────────────────────  │
│   Versão Sobra Pro                      │
│   Pagamento único                       │
│                                         │
└─────────────────────────────────────────┘
```

### SOBRA PREMIUM (Completo)

```
┌─────────────────────────────────────────┐
│                                         │
│   Sobra Premium [SaaS]                  │
│   ────────────────────────────────────  │
│                                         │
│   🏠  Painel                            │
│   💰  Despesas                          │
│   🌱  Metas & Poupança                  │
│   💳  Endividamentos                    │
│   🏦  Cartões de Crédito                │
│   📊  Relatórios                        │
│   ⚙️   Integrações                      │
│                                         │
│   ────────────────────────────────────  │
│   Versão Sobra Premium                  │
│   Pagamento único                       │
│                                         │
└─────────────────────────────────────────┘
```

---

## 2. DASHBOARD — Comparação

### SOBRA (Dashboard Básico)

```
┌────────────────────────────────────────────────────────────┐
│  Painel                                                    │
│  Visão geral do mês                                        │
│                                              [Nova despesa] │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Saldo do mês │  │   Despesas   │  │   Receitas   │    │
│  │   R$ 2.150   │  │  R$ 3.050    │  │  R$ 5.200    │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                            │
│  ┌──────────────────────┬──────────────────────────────┐  │
│  │ Gastos por categoria │  Últimos lançamentos         │  │
│  │                      │                              │  │
│  │   Gráfico pizza      │  • Supermercado - R$ 150   │  │
│  │   (6 categorias)     │  • Combustível - R$ 80     │  │
│  │                      │  • Academia - R$ 120       │  │
│  │                      │  • Aluguel - R$ 1.450      │  │
│  │                      │  • Assinaturas - R$ 65     │  │
│  └──────────────────────┴──────────────────────────────┘  │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### SOBRA PRO (Dashboard + Trends)

```
┌────────────────────────────────────────────────────────────┐
│  Painel                                                    │
│  Visão geral do mês                                        │
│                                              [Nova despesa] │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Saldo do mês │  │   Despesas   │  │Capacidade de │    │
│  │   R$ 2.150   │  │  R$ 3.050    │  │  Crédito:    │    │
│  │  ↑ +5%       │  │  ↓ -8%       │  │  R$ 5.000    │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                            │
│  ┌──────────────────────┬──────────────────────────────┐  │
│  │ Tendência (3 meses)  │  Gastos por categoria        │  │
│  │                      │                              │  │
│  │  R$                  │  Gráfico pizza               │  │
│  │  4000 ╱╲             │  (6 categorias)              │  │
│  │  3000╱  ╲╱╲          │                              │  │
│  │  2000         ↑      │                              │  │
│  │      Jan Fev Mar     │                              │  │
│  └──────────────────────┴──────────────────────────────┘  │
│                                                            │
│  ┌────────────────────────────────────────────────────┐   │
│  │ Meus Endividamentos                                │   │
│  │ • Empréstimo Banco X - R$ 15.000 (24 meses)       │   │
│  │ • Restante: R$ 12.000 | Taxa: 1.5%/mês            │   │
│  └────────────────────────────────────────────────────┘   │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### SOBRA PREMIUM (Dashboard Avançado)

```
┌────────────────────────────────────────────────────────────┐
│  Painel                                                    │
│  Visão completa: gastos, metas, dívidas                   │
│                                              [Nova despesa] │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Saldo do mês │  │   Despesas   │  │  Meta ativa  │    │
│  │   R$ 2.150   │  │  R$ 3.050    │  │  R$ 6.200    │    │
│  │  ↑ +5%       │  │  ↓ -8%       │  │  de R$ 15k   │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                            │
│  ┌──────────────────────┬──────────────────────────────┐  │
│  │ Patrimônio vs Dívida │  Progresso das Metas         │  │
│  │                      │                              │  │
│  │  Gráfico radar:      │  🌱 Reserva de emergência   │  │
│  │  • Ativo: R$ 28k     │     ████░░ 64%              │  │
│  │  • Passivo: R$ 27k   │     Guardar: R$ 735/mês     │  │
│  │  • Líquido: R$ 1k    │                              │  │
│  │                      │  🌱 Viagem de fim de ano    │  │
│  │                      │     ████████░ 88%           │  │
│  │                      │     Já tem o suficiente!    │  │
│  └──────────────────────┴──────────────────────────────┘  │
│                                                            │
│  ┌────────────────────────────────────────────────────┐   │
│  │ Alertas Importantes                                │   │
│  │ ⚠️  Fatura Nubank vence em 3 dias                  │   │
│  │ ✅ Meta "Viagem" será atingida em 2 meses!        │   │
│  │ ℹ️  Banco conectado: última sincronização há 2h   │   │
│  └────────────────────────────────────────────────────┘   │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 3. PÁGINA DE METAS — Apenas Premium

```
┌────────────────────────────────────────────────────────────┐
│  Metas & Poupança                                          │
│  Simule quanto guardar por mês para chegar lá              │
│                                             [+ Nova Meta]  │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌─────────────────────────────────────┬────────────────┐ │
│  │ Nome: [Reserva de emergência     ]  │ Valor: [15000]│ │
│  │ Já guardado: [6200]     Prazo: [📅]│  [Simular]    │ │
│  └─────────────────────────────────────┴────────────────┘ │
│                                                            │
│  ┌────────────────────┐  ┌────────────────────┐           │
│  │ 🌱 Reserva de      │  │ 🌱 Viagem de fim   │           │
│  │    emergência      │  │    de ano          │           │
│  │ ─────────────────  │  │ ─────────────────  │           │
│  │ R$ 6.200 de R$    │  │ R$ 3.100 de R$    │           │
│  │ 15.000 (41%)       │  │ 4.000 (77%)        │           │
│  │                    │  │                    │           │
│  │ Guardar:           │  │ Guardar:           │           │
│  │ R$ 735/mês         │  │ R$ 300/mês         │           │
│  │ Até: ago 2026      │  │ Até: mai 2026 ✅  │           │
│  │                    │  │                    │           │
│  │ ────────           │  │ ────────           │           │
│  │ (animação)         │  │ (animação +)       │           │
│  └────────────────────┘  └────────────────────┘           │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 4. PÁGINA DE ENDIVIDAMENTOS — Pro + Premium

### SOBRA PRO (Simples)

```
┌────────────────────────────────────────────────────────────┐
│  Endividamentos                                            │
│  Registre empréstimos e simule sua capacidade de crédito   │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────────────────────────┬──────────────────┐  │
│  │ Nome: [Empréstimo Banco X    ]   │ Tipo: [Pessoal]│  │
│  │ Valor: [15000]  Parcelas: [24]  │ Taxa: [1.5%]   │  │
│  │ Data de fim: [📅]                 │  [Adicionar]   │  │
│  └──────────────────────────────────┴──────────────────┘  │
│                                                            │
│  ┌────────────────────┐                                   │
│  │ Empréstimo Banco X │                                   │
│  │ ──────────────────  │                                   │
│  │ R$ 15.000 original │                                   │
│  │ R$ 12.000 restante │                                   │
│  │ Parcela: R$ 625    │                                   │
│  │ Taxa: 1.5%/mês     │                                   │
│  │ Término: 24 meses  │                                   │
│  │ Status: Ativo      │                                   │
│  │ [Editar] [Deletar] │                                   │
│  └────────────────────┘                                   │
│                                                            │
│  ┌────────────────────────────────────────────────────┐   │
│  │ Simulador: Posso pedir emprestado?                 │   │
│  │ ──────────────────────────────────────────────────  │   │
│  │ Renda mensal: R$ 5.200                             │   │
│  │ Despesas: R$ 3.050                                 │   │
│  │ Capacidade: R$ 2.150                               │   │
│  │ Pode pedir até: R$ 25.800 (12 meses de renda)     │   │
│  └────────────────────────────────────────────────────┘   │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### SOBRA PREMIUM (Avançado + Cartões)

```
┌────────────────────────────────────────────────────────────┐
│  Endividamentos & Cartões                                  │
│  Gerencie dívidas, cartões e tenha visão completa         │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌───────────────┐                                        │
│  │ [Empréstimos] │ [Cartões] [Ver análise]                │
│  └───────────────┘                                        │
│                                                            │
│  ┌────────────────────────────────────────────────────┐   │
│  │ Meus Cartões de Crédito                            │   │
│  │ ──────────────────────────────────────────────────  │   │
│  │                                                    │   │
│  │ Nubank 🟪                                          │   │
│  │ ────────────────────────────────                  │   │
│  │ Vencimento: 20/ago    Status: ⚠️ PRÓXIMO          │   │
│  │ Total da fatura: R$ 4.200                          │   │
│  │ Mínimo: R$ 126                                     │   │
│  │ [Marcar como pago]                                 │   │
│  │                                                    │   │
│  │ Itaú Visa 🔵                                       │   │
│  │ ────────────────────────────────                  │   │
│  │ Vencimento: 25/ago    Status: ✅ PAGO             │   │
│  │ Total da fatura: R$ 1.850                          │   │
│  │                                                    │   │
│  └────────────────────────────────────────────────────┘   │
│                                                            │
│  ┌────────────────────────────────────────────────────┐   │
│  │ Alertas de Cartão                                  │   │
│  │ ⚠️  Nubank: vencimento em 3 dias (20/ago)         │   │
│  │ ℹ️  Se pagar só o mínimo (R$ 126), a dívida       │   │
│  │    levará 43 meses para ser quitada               │   │
│  │ 💡  Sugestão: aumente pagamento para R$ 300/mês  │   │
│  └────────────────────────────────────────────────────┘   │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 5. PÁGINA DE INTEGRAÇÕES — Apenas Premium

```
┌────────────────────────────────────────────────────────────┐
│  Integrações                                               │
│  Conecte suas contas bancárias para sincronização         │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌────────────────────────────────────────────────────┐   │
│  │ 🏦 Open Finance                                    │   │
│  │ ────────────────────────────────────────────────  │   │
│  │ Status: ✅ Conectado                               │   │
│  │ Banco: Nubank                                      │   │
│  │ Última sincronização: há 2 horas                   │   │
│  │ Próxima: em 2 horas                                │   │
│  │                                                    │   │
│  │ [Sincronizar agora] [Desconectar]                  │   │
│  └────────────────────────────────────────────────────┘   │
│                                                            │
│  ┌────────────────────────────────────────────────────┐   │
│  │ 📧 Email de Notificações                           │   │
│  │ ────────────────────────────────────────────────  │   │
│  │ Status: ✅ Ativo                                   │   │
│  │ Email: seu.email@gmail.com                         │   │
│  │ Alertas de cartão vencendo: SIM                    │   │
│  │ Resumo mensal: SIM                                 │   │
│  │ Meta próxima de completar: SIM                     │   │
│  │                                                    │   │
│  │ [Editar preferências]                              │   │
│  └────────────────────────────────────────────────────┘   │
│                                                            │
│  ┌────────────────────────────────────────────────────┐   │
│  │ 🔐 Segurança & Privacidade                         │   │
│  │ ────────────────────────────────────────────────  │   │
│  │ ✅ Seus dados estão criptografados                 │   │
│  │ ✅ Conformidade LGPD                               │   │
│  │ ✅ Backups automáticos                             │   │
│  │                                                    │   │
│  │ [Politica de privacidade] [Termos de serviço]     │   │
│  └────────────────────────────────────────────────────┘   │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 6. PÁGINA DE RELATÓRIOS — Pro + Premium

### SOBRA PRO (Relatório Básico)

```
┌────────────────────────────────────────────────────────────┐
│  Relatórios                                                │
│  Exporte seus dados em PDF ou CSV                         │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ Gerador de Relatório                               │  │
│  │ ───────────────────────────────────────────────── │  │
│  │                                                  │  │
│  │ Período: [Jan 2026] até [Jan 2026]              │  │
│  │ Formato: ◉ PDF   ○ CSV                           │  │
│  │                                                  │  │
│  │                                    [Gerar]      │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                            │
│  Últimos Relatórios Gerados:                              │
│  • Relatório Jan 2026.pdf       (8 MB) [Baixar] [X]       │
│  • Relatório Dez 2025.pdf       (7 MB) [Baixar] [X]       │
│  • Dados - Dez 2025.csv         (1 MB) [Baixar] [X]       │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### SOBRA PREMIUM (Relatório Avançado)

```
┌────────────────────────────────────────────────────────────┐
│  Relatórios                                                │
│  Análise completa: despesas, metas, dívidas              │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ Gerador de Relatório Completo                      │  │
│  │ ───────────────────────────────────────────────── │  │
│  │                                                  │  │
│  │ Período: [Jan 2026] até [Jan 2026]              │  │
│  │                                                  │  │
│  │ Seções a incluir:                                │  │
│  │ ☑ Resumo Executivo                               │  │
│  │ ☑ Análise de Despesas + Gráficos                │  │
│  │ ☑ Progresso de Metas                             │  │
│  │ ☑ Endividamentos & Cartões                       │  │
│  │ ☑ Comparação com mês anterior                    │  │
│  │                                                  │  │
│  │ Formato: ◉ PDF   ○ CSV                           │  │
│  │                                                  │  │
│  │                                    [Gerar]      │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                            │
│  Últimos Relatórios:                                      │
│  • Relatório Completo Jan 2026.pdf   (12 MB) [Baixar] [X] │
│  • Relatório Completo Dez 2025.pdf   (11 MB) [Baixar] [X] │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 7. CARDS/BOTÕES DE "UPGRADE" — Tier Gating

### Quando Usuário Sobra tenta acessar Pro

```
┌────────────────────────────────────────────────────────────┐
│  Upgrade necessário                                        │
├────────────────────────────────────────────────────────────┤
│                                                            │
│         🔒 Este recurso é exclusivo Sobra Pro              │
│                                                            │
│  Você está usando a versão Sobra (básica).                │
│  Para acessar endividamentos e capacidade de crédito,     │
│  faça upgrade para Sobra Pro.                             │
│                                                            │
│           [Upgrade para Sobra Pro — R$ 97]               │
│                                                            │
│           Ou veja [Planos de Preço]                       │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### Quando Usuário Pro tenta acessar Premium

```
┌────────────────────────────────────────────────────────────┐
│  Upgrade necessário                                        │
├────────────────────────────────────────────────────────────┤
│                                                            │
│      🌱 Metas, Cartões e Open Finance                     │
│      são exclusivos Sobra Premium                          │
│                                                            │
│  Você está usando Sobra Pro. Ganhe:                       │
│  • Simulador de metas com animação                        │
│  • Controle de cartões de crédito                         │
│  • Sincronização bancária automática                      │
│  • Dashboard avançado                                     │
│                                                            │
│         [Upgrade para Sobra Premium — R$ 247]             │
│                                                            │
│         Ou explore [Comparação de Planos]                 │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 8. PÁGINA DE PRICING

```
┌────────────────────────────────────────────────────────────┐
│  Escolha seu Sobra                                         │
│  Pagamento único. Suporte vitalício.                       │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   Sobra      │  │  Sobra Pro   │  │  Sobra       │    │
│  │ (Básico)     │  │              │  │  Premium     │    │
│  │              │  │              │  │              │    │
│  │   R$ 27      │  │   R$ 97      │  │   R$ 247     │    │
│  │              │  │              │  │              │    │
│  │ Pagto único  │  │ Pagto único  │  │ Pagto único  │    │
│  │              │  │              │  │              │    │
│  │ ✅ Gastos    │  │ ✅ Gastos    │  │ ✅ Gastos    │    │
│  │ ✅ Dashboard │  │ ✅ Dashboard │  │ ✅ Dashboard │    │
│  │              │  │ ✅ Endivida. │  │ ✅ Endivida. │    │
│  │              │  │ ✅ Relatório │  │ ✅ Metas     │    │
│  │              │  │              │  │ ✅ Cartões   │    │
│  │              │  │              │  │ ✅ Open Fin. │    │
│  │              │  │              │  │ ✅ Relatório │    │
│  │              │  │              │  │              │    │
│  │ [Escolher]   │  │ [Escolher]   │  │ [Escolher]  │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                            │
│  Já tem uma licença? [Fazer login]                       │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 9. PALETA DE CORES POR TIER

### SOBRA (Simples, natural)
```
Primária:     #7fa88f (verde sage)
Secundária:   #c8952f (dourado suave)
Fundo:        #faf7ef (bege quente)
Texto:        #1c2b22 (verde-escuro)
Destaque:     #e2d9c4 (cinza quente)
```

### SOBRA PRO (Um pouco mais saturado)
```
Primária:     #5c7a99 (azul profundo)
Secundária:   #c8952f (dourado mais forte)
Fundo:        #faf7ef (bege)
Texto:        #1c2b22 (verde-escuro)
Destaque:     #a6633b (marrom para endividamentos)
```

### SOBRA PREMIUM (Rica, vibrante)
```
Primária:     #7fa88f (verde sage — metas)
Secundária:   #c8952f (dourado — dinheiro)
Acentos:      #5c7a99 (azul — dados)
              #8a5a73 (roxo — metas)
              #b0452c (vermelho — alertas)
Fundo:        #faf7ef (bege)
Texto:        #1c2b22 (verde-escuro)
```

---

## 10. COMPONENTES ÚNICOS POR TIER

### SOBRA
- ✅ Despesa Form (simples)
- ✅ Basic KPI Cards
- ✅ Chart Pizza
- ✅ Transaction List
- ✅ Checkout Button

### SOBRA PRO
- ✅ Tudo do Sobra +
- ✅ Debt Form
- ✅ Simulador de Crédito (widget)
- ✅ Chart Line (trends)
- ✅ PDF Export Button
- ✅ Email Notification Badge

### SOBRA PREMIUM
- ✅ Tudo do Pro +
- ✅ Goal Form
- ✅ Plant Animation Component
- ✅ Card Statement Form
- ✅ Advanced Dashboard Widgets
- ✅ Open Finance Connect Button
- ✅ Alert Banner Component
- ✅ Advanced Chart (Radar/Waterfall)

---

## 11. FLUXOS DE NAVEGAÇÃO

### SOBRA

```
Home (Pricing)
  ↓
Register (choose Sobra)
  ↓
Stripe Checkout
  ↓
Login
  ↓
Dashboard ← Despesas ↔ (ciclo)
  ↓
Logout → Home
```

### SOBRA PRO

```
Home (Pricing)
  ↓
Register (choose Sobra Pro)
  ↓
Stripe Checkout
  ↓
Login
  ↓
Dashboard ← Despesas ← Endividamentos ← Relatórios ↔ (ciclo)
  ↓
Logout → Home
```

### SOBRA PREMIUM

```
Home (Pricing)
  ↓
Register (choose Sobra Premium)
  ↓
Stripe Checkout
  ↓
Login
  ↓
Dashboard 
  ← Despesas
  ← Metas
  ← Endividamentos
  ← Cartões
  ← Relatórios
  ← Integrações
  ↔ (ciclo completo)
  ↓
Logout → Home
```

---

## 12. RESPONSIVIDADE

Todos os tiers devem ser **mobile-first** e responsivos:

- **375px** (smartphone pequeno): sidebar colapsada, cards em coluna
- **768px** (tablet): 2 colunas, sidebar ao lado
- **1024px+** (desktop): layout completo com sidebar + main

**No Premium**: Open Finance panel pode ser drawer/modal no mobile

---

## 13. ANIMAÇÕES & MICRO-INTERAÇÕES

### SOBRA
- ✨ Skeleton loaders
- ✨ Toast notifications
- ✨ Smooth color transitions

### SOBRA PRO
- ✨ Tudo do Sobra +
- ✨ Chart animations (line draw)
- ✨ Number counter (quando carrega stats)

### SOBRA PREMIUM
- ✨ Tudo do Pro +
- ✨ **Plant Growth Animation** (folhas aparecem, coin vira quando 100%)
- ✨ Progress bar animations
- ✨ Alert pulse (warning states)

