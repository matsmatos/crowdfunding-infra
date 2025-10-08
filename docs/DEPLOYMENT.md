# 🚀 Guia de Deploy

Este guia cobre o processo completo de deploy da plataforma Crowdfunding usando serviços gratuitos.

## 📋 Pré-requisitos

- Conta GitHub
- Conta Railway (banco de dados)
- Conta Render (backend)
- Conta Vercel (frontend)

## 1️⃣ Deploy do Banco de Dados (Railway)

### Passo 1: Criar projeto MySQL

1. Acesse [railway.app](https://railway.app)
2. Clique em "New Project"
3. Selecione "Provision MySQL"
4. Anote as credenciais:
   - `MYSQL_URL`
   - `MYSQL_USER`
   - `MYSQL_PASSWORD`
   - `MYSQL_DATABASE`

### Passo 2: Executar migrations

```bash
# Conectar ao banco Railway
mysql -h <HOST> -u <USER> -p<PASSWORD> <DATABASE> < ../crowdfunding-backend/src/main/resources/db/migration/V001__create_users_table.sql
mysql -h <HOST> -u <USER> -p<PASSWORD> <DATABASE> < ../crowdfunding-backend/src/main/resources/db/migration/V002__create_campaigns_table.sql
mysql -h <HOST> -u <USER> -p<PASSWORD> <DATABASE> < ../crowdfunding-backend/src/main/resources/db/migration/V003__create_contributions_table.sql
```

## 2️⃣ Deploy do Backend (Render)

### Passo 1: Criar Web Service

1. Acesse [render.com](https://render.com)
2. Clique em "New +" → "Web Service"
3. Conecte seu repositório `crowdfunding-backend`
4. Configure:
   - **Name:** `crowdfunding-backend`
   - **Runtime:** `Java`
   - **Build Command:** `./mvnw clean package -DskipTests`
   - **Start Command:** `java -jar target/*.jar`

### Passo 2: Configurar variáveis de ambiente

```
DATABASE_URL=jdbc:mysql://<RAILWAY_HOST>:3306/railway
DATABASE_USER=<RAILWAY_USER>
DATABASE_PASSWORD=<RAILWAY_PASSWORD>
JWT_SECRET=<GENERATE_STRONG_SECRET>
PORT=8080
```

### Passo 3: Gerar Deploy Hook

1. Em Settings → Build & Deploy
2. Copie o "Deploy Hook URL"
3. Adicione como secret no GitHub:
   - Nome: `RENDER_DEPLOY_HOOK`
   - Valor: URL copiada

## 3️⃣ Deploy do Frontend (Vercel)

### Passo 1: Criar projeto

1. Acesse [vercel.com](https://vercel.com)
2. Clique em "Add New..." → "Project"
3. Importe `crowdfunding-frontend`
4. Configure:
   - **Framework:** `Angular`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist/crowdfunding-frontend/browser`

### Passo 2: Configurar variáveis de ambiente

```
VITE_API_URL=https://crowdfunding-backend.onrender.com/api
```

### Passo 3: Configurar GitHub Actions

1. Gere um token em vercel.com/account/tokens
2. Adicione secrets no GitHub:
   - `VERCEL_TOKEN`
   - `VERCEL_ORG_ID` (em Project Settings)
   - `VERCEL_PROJECT_ID` (em Project Settings)

## 4️⃣ Configurar GitHub Actions

### Backend (.github/workflows/deploy.yml)

Já configurado! Apenas adicione o secret:
- `RENDER_DEPLOY_HOOK`

### Frontend (.github/workflows/deploy.yml)

Já configurado! Adicione os secrets:
- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`

## 5️⃣ Testar Deploy

### Backend

```bash
curl https://crowdfunding-backend.onrender.com/api/health
```

Resposta esperada:
```json
{
  "status": "UP",
  "timestamp": "2025-10-07T...",
  "service": "crowdfunding-backend"
}
```

### Frontend

Acesse: `https://your-app.vercel.app`

## 🔄 Fluxo de Deploy Automático

```
┌──────────────┐
│  git push    │
│   to main    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│GitHub Actions│
│   Triggered  │
└──────┬───────┘
       │
       ├─────────────────┐
       │                 │
       ▼                 ▼
┌──────────────┐  ┌──────────────┐
│Build Backend │  │Build Frontend│
│   + Tests    │  │   + Tests    │
└──────┬───────┘  └──────┬───────┘
       │                 │
       ▼                 ▼
┌──────────────┐  ┌──────────────┐
│Deploy Render │  │Deploy Vercel │
└──────────────┘  └──────────────┘
```

## ⚠️ Troubleshooting

### Erro: Build failed no Render

**Solução:** Verifique os logs e certifique-se que `./mvnw` tem permissão de execução:

```bash
git update-index --chmod=+x mvnw
git commit -m "Add execute permission to mvnw"
git push
```

### Erro: Frontend não conecta ao backend

**Solução:** Verifique CORS no backend (`SecurityConfiguration.java`)

### Erro: Database connection failed

**Solução:** Verifique as credenciais Railway e string de conexão

## 🎯 Checklist Final

- [ ] MySQL funcionando no Railway
- [ ] Migrations executadas
- [ ] Backend deployado no Render
- [ ] Frontend deployado no Vercel
- [ ] GitHub Actions configuradas
- [ ] Secrets configurados
- [ ] CORS habilitado
- [ ] Health checks passando
- [ ] Teste end-to-end realizado

## 📝 Próximos Passos

1. Configurar domínio customizado
2. Adicionar SSL/HTTPS
3. Configurar monitoring (UptimeRobot)
4. Setup de backups automáticos
5. Implementar rate limiting

---

**Dúvidas?** Abra uma issue no GitHub!
