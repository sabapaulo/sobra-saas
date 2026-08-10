# 📋 SOBRA — ÍNDICE COMPLETO DO PROJETO

**Versão**: 1.0  
**Última atualização**: agosto/2026  
**Status**: 🟡 Pronto para desenvolvimento  

---

## 🎯 O QUE É ESTE PROJETO?

**Sobra** é uma suite de 3 SaaS de gestão financeira com modelo de **pagamento único** (não recorrente):

- **Sobra** → Controle de gastos pessoais (R$ 27)
- **Sobra Pro** → Gastos + Endividamentos + Relatórios (R$ 97)
- **Sobra Premium** → Tudo + Metas + Cartões + Open Finance (R$ 247)

**Stack**: Next.js 15 | Supabase | Stripe | TypeScript

---

## 📚 DOCUMENTOS DISPONÍVEIS

### 1️⃣ **01-MATRIZ-FEATURES-SOBRA.md**
**O QUÊ**: Tabela detalhada de funcionalidades por tier

**Contém**:
- Matriz comparativa (Sobra vs Pro vs Premium)
- Descrição de cada módulo (controle de gastos, metas, endividamentos, etc)
- RLS policies em alto nível
- Diferenciais visuais
- Preços sugeridos
- Checklist de features críticas

**Leia quando**: Precisa entender que feature vai em qual tier

---

### 2️⃣ **02-ARQUITETURA-TECNICA-SOBRA.md**
**O QUÊ**: Especificação técnica completa

**Contém**:
- Diagrama da arquitetura (frontend, backend, Supabase, externos)
- Schema PostgreSQL completo (todas as tabelas, índices, constraints)
- RLS policies em SQL
- Fluxos de autenticação (cadastro, login, verificação de tier)
- API routes detalhadas (30+ endpoints)
- Segurança (criptografia, HTTPS, rate limiting)
- Variáveis de ambiente (.env)
- Deploy (Vercel + Supabase)
- Estrutura de pastas do projeto

**Leia quando**: Vai codificar, precisa de schemas exatos ou endpoints

---

### 3️⃣ **03-ROADMAP-DESENVOLVIMENTO-SOBRA.md**
**O QUÊ**: Timeline de desenvolvimento e sprints

**Contém**:
- Fase 0: Setup pré-dev
- **Fase 1 (Semanas 1-4): MVP Sobra**
  - Sprint 1.1: Autenticação
  - Sprint 1.2: Database + RLS
  - Sprint 1.3: CRUD Despesas
  - Sprint 1.4: Dashboard
  - Sprint 1.5: Stripe Checkout
  - Sprint 1.6: Polish
- **Fase 2 (Semanas 5-8): Sobra Pro**
  - Endividamentos, simulação, relatórios, email
- **Fase 3 (Semanas 9-12): Sobra Premium**
  - Metas, cartões, Open Finance, dashboard avançado
- **Fase 4 (Semanas 13-14): QA & Fixes**
- **Fase 5 (Semanas 15-16): Beta & Launch**

**Leia quando**: Quer saber a ordem de desenvolvimento e estimativas

---

### 4️⃣ **04-WIREFRAMES-TIERS-SOBRA.md**
**O QUÊ**: Desenhos (ASCII e descritivo) das diferenças visuais

**Contém**:
- Navegação sidebar (comparação dos 3 tiers)
- Dashboards (básico, intermediário, avançado)
- Telas de metas, endividamentos, cartões, integrações
- Cards de upgrade/upsell
- Página de preços
- Paleta de cores por tier
- Componentes únicos por tier
- Fluxos de navegação
- Responsividade (375px, 768px, 1024px)
- Animações & micro-interações

**Leia quando**: Precisa desenhar componentes, entender layout

---

### 5️⃣ **05-PLANO-TESTES-VALIDACAO-SOBRA.md**
**O QUÊ**: Estratégia completa de testes e QA

**Contém**:
- Testes unitários (funções, cálculos, validação)
- Testes de integração (API routes, webhooks)
- Testes E2E (user flows completos, Gherkin)
- Testes manuais (responsividade, acessibilidade, performance, segurança)
- Checklist por tier
- Testes de regressão
- Performance benchmarks
- Definição de "pronto para launch"
- Matriz de testes por sprint
- Incidentes & escalação

**Leia quando**: Precisa validar qualidade, escrever testes

---

## 🚀 COMO USAR ESTE ÍNDICE

### Sou desenvolvedor backend

1. Lê **02-ARQUITETURA-TECNICA** (schemas, API routes)
2. Lê **03-ROADMAP** para saber a ordem
3. Lê **05-PLANO-TESTES** para saber o que testar

---

### Sou desenvolvedor frontend

1. Lê **04-WIREFRAMES** (layouts, componentes)
2. Lê **02-ARQUITETURA** (endpoints que vai chamar)
3. Lê **05-PLANO-TESTES** (testes E2E, responsividade)

---

### Sou product manager / designer

1. Lê **01-MATRIZ-FEATURES** (entender cada tier)
2. Lê **04-WIREFRAMES** (visual das diferenças)
3. Lê **03-ROADMAP** (timeline de features)

---

### Sou QA / tester

1. Lê **05-PLANO-TESTES** (estratégia completa)
2. Lê **01-MATRIZ-FEATURES** (o que testar)
3. Lê **04-WIREFRAMES** (responsividade)

---

### Sou devops / infra

1. Lê **02-ARQUITETURA** (deploy, env vars)
2. Lê **03-ROADMAP** (fases de staging/production)

---

## 📊 RESUMO EXECUTIVO

### Por Números

| Métrica | Valor |
|---|---|
| **Tiers** | 3 (Sobra, Pro, Premium) |
| **Funcionalidades core** | ~25 |
| **API Routes** | ~30 |
| **Tabelas no DB** | 8–10 |
| **Sprints** | 6 (incluindo setup) |
| **Semanas totais** | 16 (~4 meses) |
| **Testes unitários** | ~50+ casos |
| **Testes E2E** | ~10+ user flows |

---

### Por Timeline

```
Semana  1-4: ✅ Sobra (MVP) → 1º marco
Semana  5-8: ✅ Sobra Pro → 2º marco
Semana  9-12: ✅ Sobra Premium → 3º marco
Semana 13-14: ✅ QA completo → 4º marco
Semana 15-16: ✅ Beta & Launch → Go live!
```

---

### Por Tech Stack

```
Frontend:    Next.js 15 (App Router) + React 19 + TypeScript
Backend:     Next.js API Routes
Database:    Supabase (PostgreSQL + Auth)
Payment:     Stripe (checkout único)
Email:       Resend (transacional)
Integração:  Pluggy (Open Finance)
Deploy:      Vercel + Supabase (managed)
```

---

## 🎮 QUICK START PARA COMEÇAR

### Pré-requisitos

```bash
Node.js 18+
Git
Conta Supabase (free tier ok para dev)
Conta Stripe (test mode)
Conta Vercel (para deploy)
```

### Passos iniciais

```bash
# 1. Clone o repo
git clone https://github.com/seu-user/sobra-saas.git
cd sobra-saas

# 2. Setup inicial (veja Fase 0 em 03-ROADMAP)
npm install
cp .env.example .env.local

# 3. Supabase migrations
supabase link --project-ref [seu-project-id]
supabase migration up

# 4. Start dev server
npm run dev
# Abre http://localhost:3000

# 5. Login de teste
# Email: test@example.com | Senha: Test1234!
```

---

## ✅ CHECKLIST PRÉ-DESENVOLVIMENTO

Antes de começar coding:

- [ ] Criou repo GitHub (privado ou público)
- [ ] Setup Next.js 15 com TypeScript
- [ ] Supabase projeto criado
- [ ] Stripe account + API keys obtidas
- [ ] Vercel projeto criado
- [ ] `.env.local` configurado
- [ ] Migrations Supabase prontas
- [ ] Este índice lido completamente
- [ ] Time alinhado em features e timeline
- [ ] Design system definido (cores, fonts, spacing)

---

## 🤝 COMO CONTRIBUIR

### Processo de desenvolvimento

1. **Branch**: `git checkout -b feature/nome-feature`
2. **Commit**: Mensagens descritivas em português (`feat: novo módulo`, `fix: bug em...`)
3. **Push**: `git push origin feature/...`
4. **PR**: Descreva o que mudou, screenshots se UI
5. **Review**: Aguarde aprovação (código + testes)
6. **Merge**: Apenas quando aprovado + testes passam

### Convenções

- **Pastas**: camelCase (`lib/`, `components/`, `app/`)
- **Arquivos**: camelCase para utils, PascalCase para componentes
- **Commits**: Convenção Conventional Commits (`feat:`, `fix:`, `docs:`, etc)
- **Idioma**: Código em English, comentários em português (pt-BR)

---

## 🐛 REPORTING BUGS

Se encontrar bug:

1. Verifique se já existe issue no GitHub
2. Crie issue com:
   - **Título**: Breve descrição
   - **Severidade**: Critical / High / Medium / Low
   - **Steps to reproduce**: Como repetir o bug
   - **Expected**: O que deveria acontecer
   - **Actual**: O que acontece
   - **Screenshots**: Se possível
3. Aguarde triagem pelo time

---

## 📈 MÉTRICAS DE SUCESSO

### MVP (Final de Fase 1)
- ✅ Usuarios conseguem se cadastrar, pagar e lançar despesas
- ✅ 0 bugs críticos
- ✅ LCP < 2.5s

### Beta (Final de Fase 5)
- ✅ NPS >= 7 de 20–30 beta users
- ✅ Menos de 5 bugs abertos (medium/low)
- ✅ Uptime >= 99.5%

### Production (Pós-launch)
- ✅ Conversão: 5%+ de pagantes no tier Premium
- ✅ Churn mensal: < 10% (se tiver renovação)
- ✅ Satisfação: NPS >= 8

---

## 📞 CONTATO & SUPORTE

### Time

- **Frontend Lead**: [seu-nome]
- **Backend Lead**: [seu-nome]
- **Product/Design**: [seu-nome]
- **QA Lead**: [seu-nome]

### Canais

- 💬 **Slack**: #sobra-dev
- 📋 **GitHub Issues**: para bugs e features
- 📅 **Meetings**: Dailys às 10h, Weeklies às 14h (sex)

---

## 🎓 GLOSSÁRIO

| Termo | Significado |
|---|---|
| **Sobra** | Versão básica (gastos) |
| **Sobra Pro** | Versão intermediária (gastos + endividamentos) |
| **Sobra Premium** | Versão completa (gastos + metas + cartões + Open Finance) |
| **RLS** | Row Level Security (Supabase — cada user vê só seu dados) |
| **E2E** | End-to-end (teste completo do fluxo do usuário) |
| **Tier gating** | Restrição de features por versão paga |
| **Webhook** | Notificação do Stripe quando pagamento é feito |
| **Open Finance** | Integração bancária (Pluggy) para importar transações |
| **LCP** | Largest Contentful Paint (métrica de performance) |
| **NPS** | Net Promoter Score (satisfação de clientes) |

---

## 📝 DOCUMENTO COLABORATIVO

Este índice é um **documento vivo**. Conforme o projeto avança:

- ✏️ Atualize sprints/timelines se encontrar atrasos
- ✏️ Adicione novos documentos conforme necessário
- ✏️ Remova ou arquive docs desatualizados
- ✏️ Abra PRs com melhorias

**Última revisão**: `[Data atual]`  
**Próxima revisão prevista**: Semana 4 (fim do MVP Sobra)

---

## 🎉 PRÓXIMOS PASSOS

1. **Esta semana**: Setup ambiente (Fase 0)
2. **Próxima semana**: Começar Sprint 1.1 (Autenticação)
3. **Semana seguinte**: Sprint 1.2–1.3 (Database + Despesas)
4. **Semana 4**: Sprint 1.4–1.5 (Dashboard + Stripe) → **MVP Sobra pronto!**

---

**Boa sorte! 🚀**

Dúvidas? Abra uma issue no GitHub ou pergunte no Slack.

