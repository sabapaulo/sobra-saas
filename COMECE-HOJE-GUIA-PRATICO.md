# ⏱️ COMECE HOJE — GUIA PRÁTICO (2-4 horas)

**Objetivo**: Ter o boilerplate rodando e pronto para Sprint 1.1 ainda hoje.

---

## ✅ CHECKLIST PRÉ-REQUISITOS (5 min)

Antes de começar, você tem:

- [ ] Node.js 18+ (`node -v`)
- [ ] Git instalado (`git -v`)
- [ ] Conta Supabase criada (free tier ok)
- [ ] Conta Stripe criada (test mode ok)
- [ ] Os 6 documentos baixados

Se falta algo, vá fazer agora!

---

## 📋 PASSO-A-PASSO (Estimativa: 2-4 horas)

### **HORA 0-0.5: Setup Supabase** (30 min)

#### Passo 1: Criar projeto Supabase
```
1. Vá para supabase.com
2. Login/Signup
3. Clique "New Project"
   - Name: sobra-saas
   - Database Password: seu_senha_forte
   - Region: us-east-1 (ou mais perto de você)
4. Aguarde criação (2-3 min)
5. Vá para Settings → API
6. Copie:
   - Project URL
   - anon key (NEXT_PUBLIC_SUPABASE_ANON_KEY)
   - service role key (SUPABASE_SERVICE_ROLE_KEY)
7. Guarde em um lugar seguro (ou no seu 1Password/LastPass)
```

#### Passo 2: Rodar Scripts SQL
```
1. No dashboard Supabase, clique "SQL Editor"
2. Clique "New Query"
3. Copie TODO o SCRIPT 1 do arquivo SCRIPTS-SQL-SUPABASE.md
4. Clique "Run"
5. Aguarde completar (deve aparecer ✅)
6. Repita para SCRIPT 2 (RLS policies)
```

**Verificação**: No "Table Editor", devem aparecer 6 tabelas:
- transactions
- goals
- debts
- card_statements
- payment_events
- open_finance_sync

✅ **Supabase pronto!**

---

### **HORA 0.5-1: Setup Stripe** (30 min)

#### Passo 1: Criar 3 produtos
```
1. Vá para stripe.com (test mode)
2. Menu "Products" → New product
3. Crie 3 produtos:

   PRODUTO 1: Sobra
   - Name: Sobra
   - Price: 27 BRL
   - Currency: BRL
   - Billing period: One-time
   - Copy: pricing plan ID

   PRODUTO 2: Sobra Pro
   - Name: Sobra Pro
   - Price: 97 BRL
   - Idem acima...

   PRODUTO 3: Sobra Premium
   - Name: Sobra Premium
   - Price: 247 BRL
   - Idem acima...
```

#### Passo 2: Copiar chaves
```
1. Menu "Developers" → API Keys
2. Copie:
   - Publishable key (pk_test_...)
   - Secret key (sk_test_...)
```

#### Passo 3: Setup Webhook (depois)
```
Faremos isso no Sprint 1.5 quando implementar checkout.
Por enquanto, apenas as chaves são necessárias.
```

✅ **Stripe pronto!**

---

### **HORA 1-2: Setup Next.js** (60 min)

#### Passo 1: Criar projeto
```bash
# Terminal
npx create-next-app@latest sobra-saas \
  --typescript \
  --tailwind \
  --app-router \
  --src-dir \
  --no-git \
  --import-alias '@/*'

cd sobra-saas
```

#### Passo 2: Instalar dependências
```bash
npm install @supabase/supabase-js
npm install stripe @stripe/react-js
npm install zod react-hook-form
npm install axios js-cookie zustand react-hot-toast
```

#### Passo 3: Copiar arquivos do template
```
Vá ao arquivo TEMPLATE-NEXTJS-SETUP.md e crie:

src/lib/
  - supabase.ts (copiar código)
  - auth.ts
  - types.ts

src/app/
  - middleware.ts
  - (auth)/login/page.tsx
  - (auth)/register/page.tsx
  - (app)/dashboard/page.tsx
  
.env.local (copiar de SETUP-ENV-TEMPLATE.md)
tsconfig.json (copiar)
```

#### Passo 4: Preencher `.env.local`
```bash
# Arquivo: .env.local

NEXT_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...

NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_SOBRA_PRICE_ID=price_1234...
STRIPE_SOBRA_PRO_PRICE_ID=price_5678...
STRIPE_SOBRA_PREMIUM_PRICE_ID=price_9012...

NEXT_PUBLIC_APP_URL=http://localhost:3000
JWT_SECRET=seu_secret_aleatorio_32_chars
NODE_ENV=development
```

#### Passo 5: Testar
```bash
npm run dev

# Abrir http://localhost:3000
# Deve redirecionar para http://localhost:3000/login
```

✅ **Next.js rodando!**

---

### **HORA 2-3: Testar Autenticação** (60 min)

#### Passo 1: Criar usuário de teste no Supabase
```
1. Vá para Supabase → Authentication → Users
2. Clique "Add user"
3. Email: test@example.com
4. Password: Test1234!
5. Clique "Create user"
```

#### Passo 2: Testar login
```
1. No app, vá para http://localhost:3000/register
2. Preencha:
   - Email: test@example.com
   - Password: Test1234!
   - Confirmar password: Test1234!
   - Tier: Sobra
3. Clique "Cadastrar"
4. Você deve ser redirecionado para /app/dashboard
5. Deve mostrar "Bem-vindo ao Sobra!"
```

#### Passo 3: Testar logout + login
```
1. Na página de dashboard, procure botão de logout (ainda não implementado, mas vamos adicionar)
2. Vá para /login
3. Faça login com test@example.com / Test1234!
4. Deve voltar para dashboard
```

✅ **Autenticação funcionando!**

---

### **HORA 3-3.5: Adicionar logout e sidebar básica** (30 min)

#### Passo 1: Criar componente Sidebar
Arquivo: `src/app/(app)/_components/Sidebar.tsx`

```typescript
'use client'

import Link from 'next/link'
import { useRouter } from 'next/navigation'
import { logoutUser } from '@/lib/auth'
import toast from 'react-hot-toast'

export function Sidebar() {
  const router = useRouter()

  const handleLogout = async () => {
    const { error } = await logoutUser()
    if (error) {
      toast.error('Erro ao fazer logout')
      return
    }
    toast.success('Logout realizado')
    router.push('/login')
  }

  return (
    <aside className="w-64 bg-gray-900 text-white h-screen fixed left-0 top-0 p-6">
      <h1 className="text-2xl font-bold mb-8">Sobra</h1>
      
      <nav className="space-y-4 mb-12">
        <Link href="/app/dashboard" className="block hover:text-blue-400">
          🏠 Painel
        </Link>
        <Link href="/app/despesas" className="block hover:text-blue-400">
          💰 Despesas
        </Link>
      </nav>

      <div className="fixed bottom-6 left-6">
        <button
          onClick={handleLogout}
          className="bg-red-600 hover:bg-red-700 px-4 py-2 rounded"
        >
          Sair
        </button>
      </div>
    </aside>
  )
}
```

#### Passo 2: Atualizar layout
Arquivo: `src/app/(app)/layout.tsx`

```typescript
import { Sidebar } from './_components/Sidebar'

export default function AppLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <div className="flex">
      <Sidebar />
      <main className="flex-1 ml-64 p-8">
        {children}
      </main>
    </div>
  )
}
```

#### Passo 3: Testar logout
```
1. No dashboard, clique "Sair" (botão vermelho)
2. Deve ir para /login
3. Teste login novamente
```

✅ **Sidebar + Logout funcionando!**

---

### **HORA 3.5-4: Commit e pronto!** (30 min)

#### Passo 1: Adicionar ao Git
```bash
git init
git add .
git commit -m "feat: setup inicial Next.js + Supabase + autenticação"
```

#### Passo 2: Fazer push (opcional)
```bash
git remote add origin https://github.com/seu-user/sobra-saas.git
git branch -M main
git push -u origin main
```

#### Passo 3: Documentar no README
Crie `README.md`:

```markdown
# Sobra SaaS

Gestão financeira com 3 tiers: Sobra, Sobra Pro, Sobra Premium.

## Setup Rápido

1. `npm install`
2. Preencha `.env.local` (veja SETUP-ENV-TEMPLATE.md)
3. Rode scripts SQL no Supabase (SCRIPTS-SQL-SUPABASE.md)
4. `npm run dev`
5. Vá para http://localhost:3000

## Features Atuais

- ✅ Login/Register
- ✅ Autenticação Supabase
- ✅ Sidebar + Logout
- ⏳ CRUD Despesas (Sprint 1.3)
- ⏳ Dashboard (Sprint 1.4)
- ⏳ Stripe Checkout (Sprint 1.5)

## Roadmap

Veja 03-ROADMAP-DESENVOLVIMENTO-SOBRA.md
```

✅ **Pronto para começar Sprint 1.3!**

---

## 🎉 RESUMO DO QUE VOCÊ ACABOU DE FAZER

```
✅ Setup Supabase (tabelas + RLS)
✅ Setup Stripe (3 produtos)
✅ Setup Next.js (boilerplate)
✅ Autenticação funcionando
✅ Sidebar + Logout
✅ Git ready
✅ ~2-4 horas de trabalho
```

---

## 🚀 PRÓXIMO PASSO (Amanhã/Próximos dias)

### Sprint 1.3: CRUD Despesas

Tarefas para próximo:

- [ ] `POST /api/despesas` (criar despesa)
- [ ] `GET /api/despesas` (listar despesas)
- [ ] `PUT /api/despesas/:id` (editar)
- [ ] `DELETE /api/despesas/:id` (deletar)
- [ ] Frontend: Modal/form de nova despesa
- [ ] Frontend: Tabela de despesas
- [ ] Testes unitários + E2E

**Estimativa**: 5-6 dias

---

## 📞 SE DER ERRO

### Erro: "SUPABASE_SERVICE_ROLE_KEY não definida"
```
Solução: Você copiou mas não preencheu .env.local
Verifique se o arquivo existe e tem todas as variáveis
```

### Erro: "Cannot find module @supabase/supabase-js"
```
Solução: npm install não rodou
Rode: npm install @supabase/supabase-js
```

### Erro: "Unauthorized" ao fazer login
```
Solução: Usuário de teste não criado no Supabase
Vá para Supabase → Authentication → Users
Crie: test@example.com / Test1234!
```

### Erro: "Port 3000 already in use"
```
Solução: Outra aplicação está rodando em 3000
Rodê: npm run dev -- -p 3001
```

---

## 🎯 SE VOCÊ TEM MAIS TEMPO HOJE

Se terminou tudo e ainda tem tempo:

1. **Criar página de Pricing**: `src/app/page.tsx`
   - Cards mostrando os 3 tiers
   - Botão "Cadastrar" → /register

2. **Melhorar UI**: Adicionar Tailwind classes legais
   - Cores do tema (beige, verde sage, dourado)
   - Layout mais bonito

3. **Começar Sprint 1.3**: CRUD Despesas
   - Modal de nova despesa
   - Listagem de despesas

---

## 📝 CHECKLIST FINAL

Antes de comemorar:

- [ ] `npm run dev` funciona
- [ ] http://localhost:3000/login abre
- [ ] Consegue fazer register
- [ ] Consegue fazer login
- [ ] Dashboard mostra "Bem-vindo"
- [ ] Botão "Sair" funciona
- [ ] Código está no Git

---

## 🎊 PARABÉNS!

Você tem um **boilerplate funcional** e pronto para começar a adicionar features!

**Timeline do projeto**: Fase 1 (MVP Sobra) em 4 semanas. Você está no **Dia 1 de 28**.

Quer que eu prepare um documento para **Sprint 1.3 (CRUD Despesas)** com o código já pronto?

