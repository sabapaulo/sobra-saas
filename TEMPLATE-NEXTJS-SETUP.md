# SOBRA — TEMPLATE NEXT.JS 15 PRONTO PARA USAR

**Objetivo**: Um boilerplate funcional para começar a codificar TODAY.

---

## 🚀 QUICK START (5 minutos)

```bash
# 1. Criar novo projeto
npx create-next-app@latest sobra-saas \
  --typescript \
  --tailwind \
  --app-router \
  --src-dir \
  --no-git \
  --import-alias '@/*'

cd sobra-saas

# 2. Instalar dependências essenciais
npm install @supabase/supabase-js
npm install stripe @stripe/react-js
npm install zod react-hook-form
npm install axios
npm install js-cookie
npm install zustand
npm install react-hot-toast

# 3. Copiar .env.local (veja SETUP-ENV-TEMPLATE.md)
cp .env.example .env.local
# Preencher com seus valores Supabase + Stripe

# 4. Criar estrutura de pastas (veja abaixo)

# 5. Rodar o servidor
npm run dev

# Abrir http://localhost:3000
```

---

## 📁 ESTRUTURA DE PASTAS

Crie esta estrutura:

```
sobra-saas/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   ├── register/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── (app)/
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx
│   │   │   ├── despesas/
│   │   │   │   └── page.tsx
│   │   │   ├── layout.tsx
│   │   │   └── _components/
│   │   │       ├── Sidebar.tsx
│   │   │       └── Topbar.tsx
│   │   ├── api/
│   │   │   ├── auth/
│   │   │   │   ├── register/
│   │   │   │   │   └── route.ts
│   │   │   │   ├── login/
│   │   │   │   │   └── route.ts
│   │   │   │   └── logout/
│   │   │   │       └── route.ts
│   │   │   ├── despesas/
│   │   │   │   └── route.ts
│   │   │   └── webhooks/
│   │   │       └── stripe/
│   │   │           └── route.ts
│   │   ├── middleware.ts
│   │   └── layout.tsx
│   ├── components/
│   │   ├── ui/
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Card.tsx
│   │   │   └── ...
│   │   └── auth/
│   │       ├── LoginForm.tsx
│   │       └── RegisterForm.tsx
│   ├── lib/
│   │   ├── supabase.ts
│   │   ├── supabase-server.ts
│   │   ├── auth.ts
│   │   ├── types.ts
│   │   └── utils.ts
│   └── styles/
│       └── globals.css
├── public/
│   └── (assets aqui)
├── .env.local (gitignored)
├── .env.example
├── tsconfig.json
├── tailwind.config.js
└── package.json
```

---

## 📝 ARQUIVOS ESSENCIAIS

### 1. `package.json`

```json
{
  "name": "sobra-saas",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "type-check": "tsc --noEmit"
  },
  "dependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "next": "^15.0.0",
    "@supabase/supabase-js": "^2.38.0",
    "stripe": "^14.0.0",
    "@stripe/react-js": "^3.0.0",
    "zod": "^3.22.0",
    "react-hook-form": "^7.48.0",
    "axios": "^1.6.0",
    "js-cookie": "^3.0.5",
    "zustand": "^4.4.0",
    "react-hot-toast": "^2.4.1"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "typescript": "^5.0.0",
    "tailwindcss": "^3.3.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "eslint": "^8.0.0",
    "eslint-config-next": "^15.0.0"
  }
}
```

---

### 2. `src/lib/supabase.ts` (Cliente)

```typescript
import { createBrowserClient } from '@supabase/ssr'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL || ''
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY || ''

export const supabase = createBrowserClient(supabaseUrl, supabaseAnonKey)

export async function getCurrentUser() {
  const { data: { user }, error } = await supabase.auth.getUser()
  return { user, error }
}

export async function getUserTier(userId: string) {
  const { data, error } = await supabase
    .from('payment_events')
    .select('tier')
    .eq('user_id', userId)
    .eq('status', 'succeeded')
    .order('created_at', { ascending: false })
    .limit(1)
    .single()
  
  return { tier: data?.tier || 'sobra', error }
}
```

---

### 3. `src/lib/auth.ts` (Autenticação)

```typescript
import { supabase } from './supabase'
import { ZodError } from 'zod'

export async function registerUser(
  email: string,
  password: string,
  tier: 'sobra' | 'sobra_pro' | 'sobra_premium'
) {
  try {
    // 1. Criar usuário no Supabase Auth
    const { data, error } = await supabase.auth.signUp({
      email,
      password,
    })

    if (error) throw error
    if (!data.user) throw new Error('User not created')

    // 2. Registrar pagamento pendente
    const { error: paymentError } = await supabase
      .from('payment_events')
      .insert({
        user_id: data.user.id,
        tier,
        status: 'pending',
        amount: getTierPrice(tier),
        currency: 'BRL',
      })

    if (paymentError) throw paymentError

    return { user: data.user, error: null }
  } catch (error) {
    console.error('Register error:', error)
    return { user: null, error }
  }
}

export async function loginUser(email: string, password: string) {
  try {
    const { data, error } = await supabase.auth.signInWithPassword({
      email,
      password,
    })

    if (error) throw error

    return { session: data.session, error: null }
  } catch (error) {
    console.error('Login error:', error)
    return { session: null, error }
  }
}

export async function logoutUser() {
  const { error } = await supabase.auth.signOut()
  return { error }
}

function getTierPrice(tier: string): number {
  const prices: Record<string, number> = {
    sobra: 27,
    sobra_pro: 97,
    sobra_premium: 247,
  }
  return prices[tier] || 27
}
```

---

### 4. `src/lib/types.ts` (TypeScript)

```typescript
export type Tier = 'sobra' | 'sobra_pro' | 'sobra_premium'

export type TransactionType = 'expense' | 'income'

export type Category = 
  | 'moradia'
  | 'alimentacao'
  | 'transporte'
  | 'lazer'
  | 'saude'
  | 'outros'

export interface User {
  id: string
  email: string
  tier: Tier
}

export interface Transaction {
  id: string
  user_id: string
  type: TransactionType
  description: string
  category: Category
  amount: number
  transaction_date: string
  notes?: string
  created_at: string
  updated_at: string
}

export interface Goal {
  id: string
  user_id: string
  name: string
  target_amount: number
  current_amount: number
  target_date: string
  status: 'active' | 'completed' | 'abandoned'
  created_at: string
  updated_at: string
}

export interface PaymentEvent {
  id: string
  user_id: string
  stripe_session_id: string
  tier: Tier
  amount: number
  status: 'pending' | 'succeeded' | 'failed' | 'canceled'
  paid_at?: string
  created_at: string
}
```

---

### 5. `src/app/middleware.ts` (Proteção de rotas)

```typescript
import { type NextRequest, NextResponse } from 'next/server'

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl

  // 1. Pega JWT do cookie
  const jwt = request.cookies.get('access-token')?.value

  // 2. Se tenta acessar /app mas não está logado → redireciona para login
  if (pathname.startsWith('/app') && !jwt) {
    return NextResponse.redirect(new URL('/login', request.url))
  }

  // 3. Se tenta acessar /login ou /register mas está logado → redireciona para dashboard
  if ((pathname === '/login' || pathname === '/register') && jwt) {
    return NextResponse.redirect(new URL('/app/dashboard', request.url))
  }

  return NextResponse.next()
}

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico).*)'],
}
```

---

### 6. `src/app/(auth)/register/page.tsx` (Formulário de Cadastro)

```typescript
'use client'

import { useState } from 'react'
import { registerUser } from '@/lib/auth'
import { useRouter } from 'next/navigation'
import toast from 'react-hot-toast'

export default function RegisterPage() {
  const router = useRouter()
  const [loading, setLoading] = useState(false)
  const [formData, setFormData] = useState({
    email: '',
    password: '',
    confirmPassword: '',
    tier: 'sobra' as const,
  })

  const handleChange = (e: React.ChangeEvent<HTMLInputElement | HTMLSelectElement>) => {
    const { name, value } = e.target
    setFormData(prev => ({ ...prev, [name]: value }))
  }

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    
    if (formData.password !== formData.confirmPassword) {
      toast.error('Senhas não conferem')
      return
    }

    setLoading(true)
    const { user, error } = await registerUser(
      formData.email,
      formData.password,
      formData.tier
    )

    if (error) {
      toast.error(`Erro: ${error.message}`)
      setLoading(false)
      return
    }

    if (user) {
      toast.success('Cadastro realizado! Redirecionando...')
      // TODO: Redirecionar para Stripe checkout
      setTimeout(() => router.push('/app/dashboard'), 1000)
    }
  }

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <div className="max-w-md w-full bg-white p-8 rounded-lg shadow-md">
        <h1 className="text-2xl font-bold mb-6">Cadastre-se no Sobra</h1>

        <form onSubmit={handleSubmit} className="space-y-4">
          <div>
            <label className="block text-sm font-medium">Email</label>
            <input
              type="email"
              name="email"
              value={formData.email}
              onChange={handleChange}
              required
              className="w-full px-3 py-2 border border-gray-300 rounded-md"
            />
          </div>

          <div>
            <label className="block text-sm font-medium">Senha</label>
            <input
              type="password"
              name="password"
              value={formData.password}
              onChange={handleChange}
              required
              className="w-full px-3 py-2 border border-gray-300 rounded-md"
            />
          </div>

          <div>
            <label className="block text-sm font-medium">Confirmar senha</label>
            <input
              type="password"
              name="confirmPassword"
              value={formData.confirmPassword}
              onChange={handleChange}
              required
              className="w-full px-3 py-2 border border-gray-300 rounded-md"
            />
          </div>

          <div>
            <label className="block text-sm font-medium">Escolha seu Sobra</label>
            <select
              name="tier"
              value={formData.tier}
              onChange={handleChange}
              className="w-full px-3 py-2 border border-gray-300 rounded-md"
            >
              <option value="sobra">Sobra (R$ 27)</option>
              <option value="sobra_pro">Sobra Pro (R$ 97)</option>
              <option value="sobra_premium">Sobra Premium (R$ 247)</option>
            </select>
          </div>

          <button
            type="submit"
            disabled={loading}
            className="w-full bg-blue-600 text-white py-2 rounded-md font-medium hover:bg-blue-700 disabled:opacity-50"
          >
            {loading ? 'Cadastrando...' : 'Cadastrar'}
          </button>
        </form>

        <p className="text-center text-sm text-gray-600 mt-4">
          Já tem conta? <a href="/login" className="text-blue-600">Faça login</a>
        </p>
      </div>
    </div>
  )
}
```

---

### 7. `src/app/(auth)/login/page.tsx` (Login)

```typescript
'use client'

import { useState } from 'react'
import { loginUser } from '@/lib/auth'
import { useRouter } from 'next/navigation'
import toast from 'react-hot-toast'

export default function LoginPage() {
  const router = useRouter()
  const [loading, setLoading] = useState(false)
  const [formData, setFormData] = useState({
    email: '',
    password: '',
  })

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const { name, value } = e.target
    setFormData(prev => ({ ...prev, [name]: value }))
  }

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    setLoading(true)

    const { session, error } = await loginUser(formData.email, formData.password)

    if (error) {
      toast.error(`Erro: ${error.message}`)
      setLoading(false)
      return
    }

    if (session) {
      toast.success('Login realizado!')
      router.push('/app/dashboard')
    }
  }

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <div className="max-w-md w-full bg-white p-8 rounded-lg shadow-md">
        <h1 className="text-2xl font-bold mb-6">Login — Sobra</h1>

        <form onSubmit={handleSubmit} className="space-y-4">
          <div>
            <label className="block text-sm font-medium">Email</label>
            <input
              type="email"
              name="email"
              value={formData.email}
              onChange={handleChange}
              required
              className="w-full px-3 py-2 border border-gray-300 rounded-md"
            />
          </div>

          <div>
            <label className="block text-sm font-medium">Senha</label>
            <input
              type="password"
              name="password"
              value={formData.password}
              onChange={handleChange}
              required
              className="w-full px-3 py-2 border border-gray-300 rounded-md"
            />
          </div>

          <button
            type="submit"
            disabled={loading}
            className="w-full bg-blue-600 text-white py-2 rounded-md font-medium hover:bg-blue-700 disabled:opacity-50"
          >
            {loading ? 'Entrando...' : 'Entrar'}
          </button>
        </form>

        <p className="text-center text-sm text-gray-600 mt-4">
          Não tem conta? <a href="/register" className="text-blue-600">Cadastre-se</a>
        </p>
      </div>
    </div>
  )
}
```

---

### 8. `src/app/(app)/dashboard/page.tsx` (Dashboard básico)

```typescript
'use client'

import { useEffect, useState } from 'react'
import { getCurrentUser, getUserTier } from '@/lib/supabase'

export default function DashboardPage() {
  const [user, setUser] = useState<any>(null)
  const [tier, setTier] = useState<string>('sobra')
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    const loadUser = async () => {
      const { user, error } = await getCurrentUser()
      if (user) {
        setUser(user)
        const { tier: userTier } = await getUserTier(user.id)
        setTier(userTier)
      }
      setLoading(false)
    }
    loadUser()
  }, [])

  if (loading) return <div>Carregando...</div>
  if (!user) return <div>Não autenticado</div>

  return (
    <div className="p-8">
      <h1 className="text-3xl font-bold mb-4">Bem-vindo ao Sobra!</h1>
      <p className="text-gray-600 mb-8">Usuário: {user.email}</p>
      <p className="text-lg font-semibold">Versão: <span className="text-blue-600">{tier.toUpperCase()}</span></p>

      <div className="grid grid-cols-3 gap-4 mt-8">
        <div className="bg-white p-6 rounded-lg shadow">
          <h3 className="text-sm text-gray-600">Saldo do Mês</h3>
          <p className="text-2xl font-bold">R$ 0,00</p>
        </div>
        <div className="bg-white p-6 rounded-lg shadow">
          <h3 className="text-sm text-gray-600">Total de Despesas</h3>
          <p className="text-2xl font-bold">R$ 0,00</p>
        </div>
        <div className="bg-white p-6 rounded-lg shadow">
          <h3 className="text-sm text-gray-600">Transações</h3>
          <p className="text-2xl font-bold">0</p>
        </div>
      </div>

      <p className="text-sm text-gray-500 mt-8">Dashboard básico — features virão em breve!</p>
    </div>
  )
}
```

---

### 9. `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "jsx": "preserve",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

---

### 10. `.env.example`

```bash
# Copie para .env.local e preencha com seus valores

# SUPABASE
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# STRIPE
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
STRIPE_SOBRA_PRICE_ID=
STRIPE_SOBRA_PRO_PRICE_ID=
STRIPE_SOBRA_PREMIUM_PRICE_ID=

# EMAIL
RESEND_API_KEY=

# APP
NEXT_PUBLIC_APP_URL=http://localhost:3000
JWT_SECRET=
NODE_ENV=development
```

---

## ✅ CHECKLIST SETUP

Quando terminar:

- [ ] `npm install` rodou sem erros
- [ ] `.env.local` preenchido (Supabase + Stripe)
- [ ] Supabase tabelas criadas (Scripts SQL rodados)
- [ ] `npm run dev` funciona em http://localhost:3000
- [ ] Consegue acessar `/register`
- [ ] Consegue acessar `/login`
- [ ] Consegue fazer login com usuário de teste (criado no Supabase)

---

## 🎯 PRÓXIMO PASSO

Agora você tem o boilerplate pronto! 

**Próxima etapa**: Sprint 1.1 — Completar autenticação real (webhook Stripe, registro no banco).

Quer que eu crie um arquivo com **as tarefas específicas do Sprint 1.1** já com código pronto?

