# 📂 ÍNDICE DE ARQUIVOS — QUAL É QUAL?

Você tem **10 arquivos** na pasta outputs. Veja abaixo o que cada um faz:

---

## 🏗️ ARQUIVOS ORIGINAIS (Documentação do Projeto)

### 1. **00-INDICE-PROJETO-SOBRA.md**
**O que é**: Overview executivo de todo o projeto Sobra  
**Quando ler**: Primeira coisa. Para entender a visão geral.  
**Tamanho**: ~2000 palavras  
**Ação**: Leia completo, compartilhe com o time  

---

### 2. **01-MATRIZ-FEATURES-SOBRA.md**
**O que é**: Tabela detalhada: qual feature vai em qual tier?  
**Quando ler**: Para refinar o scope do projeto com seu time  
**Contém**:
- Comparação Sobra vs Pro vs Premium
- Módulos: Gastos, Metas, Endividamentos, Cartões, Open Finance
- Preços sugeridos
- Checklist de features críticas

**Ação**: 
- Valide com seu PM/designer
- Ajuste preços se necessário
- Confirme que faltam/sobraram features

---

### 3. **02-ARQUITETURA-TECNICA-SOBRA.md**
**O que é**: Especificação técnica (schemas SQL, endpoints, fluxos)  
**Quando ler**: Quando vai começar a codificar  
**Contém**:
- Schema PostgreSQL completo
- Fluxos de autenticação
- 30+ API routes
- Variáveis de ambiente

**Ação**: Guarde como referência durante o desenvolvimento

---

### 4. **03-ROADMAP-DESENVOLVIMENTO-SOBRA.md**
**O que é**: Timeline: qual sprint quando? Quanto tempo cada coisa leva?  
**Quando ler**: Para planejar as próximas 16 semanas  
**Contém**:
- Fase 0: Setup (este fim de semana)
- Fase 1: MVP Sobra (Semanas 1-4)
- Fase 2: Sobra Pro (Semanas 5-8)
- Fase 3: Sobra Premium (Semanas 9-12)
- Fase 4: QA (Semanas 13-14)
- Fase 5: Beta & Launch (Semanas 15-16)

**Ação**: Use como checklist semanal

---

### 5. **04-WIREFRAMES-TIERS-SOBRA.md**
**O que é**: Desenhos e layouts de cada tier  
**Quando ler**: Se é designer ou quer entender a UI de cada versão  
**Contém**:
- Wireframes ASCII
- Comparação de dashboards
- Componentes únicos por tier
- Paleta de cores

**Ação**: Passe para designer, refine cores e componentes

---

### 6. **05-PLANO-TESTES-VALIDACAO-SOBRA.md**
**O que é**: QA checklist: como testar tudo?  
**Quando ler**: Quando começar a fazer testes (Sprint 1.6 / Fase 4)  
**Contém**:
- Testes unitários (~50+ casos)
- Testes E2E (10+ user flows)
- Performance benchmarks
- Definição de "pronto para launch"

**Ação**: Use como guia de QA durante o projeto

---

## 🚀 ARQUIVOS DE SETUP (Comece HOJE!)

### 7. **COMECE-HOJE-GUIA-PRATICO.md** ⭐ LEIA PRIMEIRO
**O que é**: Passo-a-passo para ter o projeto rodando em 2-4 horas  
**Quando ler**: AGORA, antes de tudo  
**Contém**:
- Setup Supabase (scripts SQL)
- Setup Stripe
- Setup Next.js (boilerplate)
- Testar autenticação
- Commit no Git

**Ação**: Siga este guia etapa por etapa TODAY

---

### 8. **SETUP-ENV-TEMPLATE.md**
**O que é**: Template `.env.local` com todas as variáveis  
**Quando ler**: Quando for preencher `.env.local`  
**Contém**:
- SUPABASE_URL
- STRIPE_PUBLISHABLE_KEY
- JWT_SECRET
- etc

**Ação**: Copie para `.env.local` e preencha com seus valores

---

### 9. **SCRIPTS-SQL-SUPABASE.md**
**O que é**: Comandos SQL prontos para copiar/colar no Supabase  
**Quando ler**: Na hora que fizer Setup Supabase  
**Contém**:
- SCRIPT 1: Criar tabelas
- SCRIPT 2: Habilitar RLS

**Ação**: Copy/paste cada script no Supabase SQL Editor

---

### 10. **TEMPLATE-NEXTJS-SETUP.md**
**O que é**: Código pronto: estrutura de pastas, arquivos base  
**Quando ler**: Quando for criar o projeto Next.js  
**Contém**:
- `package.json`
- `lib/supabase.ts`
- `lib/auth.ts`
- `app/(auth)/register/page.tsx`
- `app/(auth)/login/page.tsx`
- etc

**Ação**: Copie os códigos para criar seus arquivos

---

## 🗺️ MAPA MENTAL: POR ONDE COMEÇAR?

```
DIA 1 (HOJE):
├─ 1. Leia: 00-INDICE-PROJETO-SOBRA.md (overview)
├─ 2. Siga: COMECE-HOJE-GUIA-PRATICO.md
│   ├─ Setup Supabase (use SCRIPTS-SQL-SUPABASE.md)
│   ├─ Setup Stripe
│   ├─ Setup Next.js (use TEMPLATE-NEXTJS-SETUP.md)
│   ├─ Use .env template (SETUP-ENV-TEMPLATE.md)
│   └─ Testar login/logout
└─ ✅ DONE — boilerplate rodando

SEMANA 1-2 (Próxima):
├─ Leia: 01-MATRIZ-FEATURES-SOBRA.md (validar scope)
├─ Leia: 02-ARQUITETURA-TECNICA-SOBRA.md (referência)
├─ Siga: 03-ROADMAP-DESENVOLVIMENTO-SOBRA.md (Sprint 1.2-1.3)
└─ Implemente CRUD Despesas

DEPOIS:
├─ 04-WIREFRAMES-TIERS-SOBRA.md (quando fizer UI)
├─ 05-PLANO-TESTES-VALIDACAO-SOBRA.md (quando testar)
└─ Próximos sprints por sequência do roadmap
```

---

## ⏱️ ORDEM RECOMENDADA DE LEITURA

### Para Desenvolvedores Backend
1. **00-INDICE-PROJETO-SOBRA.md** (15 min)
2. **COMECE-HOJE-GUIA-PRATICO.md** (2-4 horas, ação)
3. **02-ARQUITETURA-TECNICA-SOBRA.md** (30 min, referência)
4. **03-ROADMAP-DESENVOLVIMENTO-SOBRA.md** (10 min)
5. **05-PLANO-TESTES-VALIDACAO-SOBRA.md** (semana 13+)

### Para Desenvolvedores Frontend
1. **00-INDICE-PROJETO-SOBRA.md** (15 min)
2. **COMECE-HOJE-GUIA-PRATICO.md** (2-4 horas, ação)
3. **04-WIREFRAMES-TIERS-SOBRA.md** (20 min)
4. **02-ARQUITETURA-TECNICA-SOBRA.md** (endpoints que vai chamar)
5. **05-PLANO-TESTES-VALIDACAO-SOBRA.md** (quando testar)

### Para Product Managers
1. **00-INDICE-PROJETO-SOBRA.md** (15 min)
2. **01-MATRIZ-FEATURES-SOBRA.md** (20 min)
3. **03-ROADMAP-DESENVOLVIMENTO-SOBRA.md** (15 min)
4. **04-WIREFRAMES-TIERS-SOBRA.md** (15 min)

### Para QA/Testers
1. **00-INDICE-PROJETO-SOBRA.md** (15 min)
2. **05-PLANO-TESTES-VALIDACAO-SOBRA.md** (60 min)
3. **01-MATRIZ-FEATURES-SOBRA.md** (20 min)
4. **COMECE-HOJE-GUIA-PRATICO.md** (setup)

### Para Designers
1. **00-INDICE-PROJETO-SOBRA.md** (15 min)
2. **04-WIREFRAMES-TIERS-SOBRA.md** (30 min)
3. **01-MATRIZ-FEATURES-SOBRA.md** (20 min)

---

## 🔍 PROCURANDO ALGO ESPECÍFICO?

| Preciso de... | Arquivo |
|---|---|
| Entender o projeto completo | 00-INDICE-PROJETO-SOBRA.md |
| Qual feature em qual tier? | 01-MATRIZ-FEATURES-SOBRA.md |
| Schema do banco de dados | 02-ARQUITETURA-TECNICA-SOBRA.md |
| Endpoints da API | 02-ARQUITETURA-TECNICA-SOBRA.md |
| Timeline de desenvolvimento | 03-ROADMAP-DESENVOLVIMENTO-SOBRA.md |
| Wireframes/layouts | 04-WIREFRAMES-TIERS-SOBRA.md |
| Como testar? | 05-PLANO-TESTES-VALIDACAO-SOBRA.md |
| Começar HOJE | COMECE-HOJE-GUIA-PRATICO.md |
| Variáveis de ambiente | SETUP-ENV-TEMPLATE.md |
| Scripts SQL | SCRIPTS-SQL-SUPABASE.md |
| Código Next.js pronto | TEMPLATE-NEXTJS-SETUP.md |

---

## 📊 TAMANHO DE CADA ARQUIVO

| Arquivo | Tamanho | Tempo de leitura |
|---|---|---|
| 00-INDICE | 5 KB | 10 min |
| 01-MATRIZ | 8 KB | 15 min |
| 02-ARQUITETURA | 25 KB | 30 min |
| 03-ROADMAP | 15 KB | 20 min |
| 04-WIREFRAMES | 12 KB | 20 min |
| 05-PLANO-TESTES | 18 KB | 30 min |
| COMECE-HOJE | 12 KB | 2-4 horas (ação!) |
| SETUP-ENV | 3 KB | 5 min |
| SCRIPTS-SQL | 8 KB | 10 min |
| TEMPLATE-NEXTJS | 20 KB | 30 min |
| **TOTAL** | **126 KB** | **3 horas (leitura)** |

---

## ✅ BEFORE YOU START

Checklist pré-requisitos:

- [ ] Node.js 18+ (`node -v`)
- [ ] Git (`git -v`)
- [ ] Conta Supabase criada (free.supabase.com)
- [ ] Conta Stripe criada (stripe.com, test mode)
- [ ] Todos os 10 arquivos baixados
- [ ] 2-4 horas livres (para fazer Setup)

---

## 🆘 NÃO ENTENDO O QUE FAZER

Se estiver confuso:

1. **Comece AQUI**: COMECE-HOJE-GUIA-PRATICO.md
   - É um passo-a-passo claro
   - Tempo estimado: 2-4 horas
   - Você vai ter o app rodando

2. **Depois**: 00-INDICE-PROJETO-SOBRA.md
   - Entender a visão geral
   - Contexto de todo o projeto

3. **Perguntas técnicas**: 02-ARQUITETURA-TECNICA-SOBRA.md

---

## 🎯 A PARTIR DE AGORA

### **Hoje (Fim de semana)**
- Siga COMECE-HOJE-GUIA-PRATICO.md
- Setup + autenticação básica
- Commit no Git

### **Segunda/Terça (Semana 1)**
- Leia 02-ARQUITETURA-TECNICA-SOBRA.md
- Implemente CRUD Despesas (Sprint 1.3)
- Escreva testes unitários

### **Quarta/Quinta (Semana 1-2)**
- Dashboard básico (Sprint 1.4)
- Gráfico pizza
- KPI cards

### **Sexta (Semana 2)**
- Integração Stripe (Sprint 1.5)
- Checkout funcional
- Webhook Stripe

### **Semana 3-4**
- Polish + testes
- Deploy em staging
- Pronto para Fase 2 (Sobra Pro)

---

## 💡 DICA IMPORTANTE

**Estes arquivos são seu "single source of truth"** para todo o projeto.

Quando você estiver implementando e se perder:
1. Volte para o roadmap (03-ROADMAP)
2. Cheque a arquitetura (02-ARQUITETURA)
3. Valide com a matriz de features (01-MATRIZ)

Assim você fica sempre alinhado com o plano.

---

## 🚀 VOCÊ ESTÁ PRONTO!

Tem tudo que precisa para começar TODAY.

**Próxima etapa**: Abra **COMECE-HOJE-GUIA-PRATICO.md** e siga passo-a-passo.

Boa sorte! 🎉

