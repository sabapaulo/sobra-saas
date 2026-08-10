# SOBRA — SETUP DE AMBIENTE (.env.local)

Copie este arquivo para `.env.local` na raiz do projeto e preencha com seus valores.

```bash
# ============ SUPABASE ============
NEXT_PUBLIC_SUPABASE_URL=https://[seu-project-id].supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc... # Servidor apenas, nunca no frontend

# ============ STRIPE ============
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_test_...

# ============ PREÇOS STRIPE (Copiar do dashboard Stripe) ============
# Criar 3 produtos (Sobra, Sobra Pro, Sobra Premium)
# e copiar os price IDs:
STRIPE_SOBRA_PRICE_ID=price_1234...
STRIPE_SOBRA_PRO_PRICE_ID=price_5678...
STRIPE_SOBRA_PREMIUM_PRICE_ID=price_9012...

# ============ EMAIL (Resend) ============
RESEND_API_KEY=re_...

# ============ OPEN FINANCE (Pluggy) — Premium apenas ============
PLUGGY_CLIENT_ID=...
PLUGGY_CLIENT_SECRET=...

# ============ APP URL ============
NEXT_PUBLIC_APP_URL=http://localhost:3000 # dev
# NEXT_PUBLIC_APP_URL=https://sobra.com.br # production

# ============ JWT SECRET (gerar com: openssl rand -hex 32) ============
JWT_SECRET=seu_secret_aleatorio_aqui_32_caracteres

# ============ NODE ENV ============
NODE_ENV=development # ou production
```

---

## 🔧 COMO PREENCHER

### **1. Supabase**
```
1. Vá para supabase.com
2. Crie novo projeto
3. Menu "Project Settings" → API
4. Copie:
   - Project URL → NEXT_PUBLIC_SUPABASE_URL
   - anon key → NEXT_PUBLIC_SUPABASE_ANON_KEY
   - service role key → SUPABASE_SERVICE_ROLE_KEY
```

### **2. Stripe**
```
1. Vá para stripe.com (test mode)
2. Menu "Developers" → API Keys
3. Copie:
   - Publishable key → NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
   - Secret key → STRIPE_SECRET_KEY
4. Crie os 3 produtos e copie os price IDs
5. Webhook: Menu "Webhooks" → copie endpoint secret
```

### **3. JWT Secret**
```bash
# Terminal (macOS/Linux):
openssl rand -hex 32

# Windows (PowerShell):
[System.Convert]::ToHexString([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
```

### **4. Resend (Email)**
```
1. Vá para resend.com
2. Crie API key
3. Copie → RESEND_API_KEY
```

### **5. Pluggy (Open Finance)**
```
1. Vá para pluggy.ai
2. Crie app
3. Copie credentials
```

---

## ✅ Checklist

Antes de `npm run dev`:

- [ ] NEXT_PUBLIC_SUPABASE_URL preenchida
- [ ] NEXT_PUBLIC_SUPABASE_ANON_KEY preenchida
- [ ] STRIPE_PUBLISHABLE_KEY preenchida
- [ ] STRIPE_SECRET_KEY preenchida
- [ ] JWT_SECRET preenchida (32 hex chars)
- [ ] APP_URL correta (localhost:3000 para dev)

Seu `.env.local` está pronto! ✅

