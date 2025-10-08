# 🏗️ Crowdfunding Infrastructure

Configurações de infraestrutura, Docker, CI/CD e documentação do projeto Crowdfunding Platform.

## 📋 Conteúdo

- **Docker Compose** - Ambiente de desenvolvimento local completo
- **Workflows GitHub Actions** - CI/CD automatizado
- **Scripts SQL** - Inicialização do banco de dados
- **Diagramas** - Arquitetura e fluxos do sistema
- **Documentação** - Guias e especificações

## 🐳 Docker Compose

### Iniciar todos os serviços

```bash
docker-compose up -d
```

### Serviços disponíveis

| Serviço  | Porta | Descrição                    |
|----------|-------|------------------------------|
| MySQL    | 3306  | Banco de dados               |
| Backend  | 8080  | API REST Spring Boot         |
| Frontend | 4200  | Interface Angular            |

### Parar todos os serviços

```bash
docker-compose down
```

### Limpar volumes (dados do banco)

```bash
docker-compose down -v
```

## 🔧 Variáveis de Ambiente

### Backend (.env)

```env
DATABASE_URL=jdbc:mysql://localhost:3306/crowdfunding
DATABASE_USER=crowdfunding_user
DATABASE_PASSWORD=crowdfunding_pass
JWT_SECRET=your-secret-key-min-256-bits
PORT=8080
```

### Frontend (.env)

```env
VITE_API_URL=http://localhost:8080/api
```

## 🚀 Deploy

### Railway (MySQL)

1. Crie uma conta em [railway.app](https://railway.app)
2. Crie um novo projeto MySQL
3. Copie as credenciais de conexão
4. Execute os scripts de migração

### Render (Backend)

1. Conecte seu repositório GitHub
2. Crie um novo Web Service
3. Configure as variáveis de ambiente
4. Deploy automático via GitHub Actions

### Vercel (Frontend)

1. Conecte seu repositório GitHub
2. Configure as variáveis de ambiente
3. Deploy automático via GitHub Actions

## 📊 Arquitetura

```
┌─────────────┐
│   Browser   │
└──────┬──────┘
       │
       ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│  Angular    │─────▶│ Spring Boot │─────▶│   MySQL     │
│  Frontend   │      │   Backend   │      │  Database   │
└─────────────┘      └─────────────┘      └─────────────┘
  (Vercel)            (Render)             (Railway)
```

## 🔄 Fluxo de CI/CD

### Push para `main`:
1. GitHub Actions inicia
2. Build do projeto
3. Testes automatizados
4. Deploy para produção
5. Health check

## 📝 Scripts Úteis

### Backup do banco de dados

```bash
docker exec crowdfunding-mysql mysqldump -u root -proot crowdfunding > backup.sql
```

### Restaurar backup

```bash
docker exec -i crowdfunding-mysql mysql -u root -proot crowdfunding < backup.sql
```

### Logs dos containers

```bash
docker-compose logs -f [service-name]
```

## 🔐 Segurança

- ✅ JWT Authentication
- ✅ HTTPS em produção
- ✅ Variáveis de ambiente
- ✅ CORS configurado
- ✅ Rate limiting (TODO)
- ✅ SQL Injection protection (JDBI prepared statements)

## 📚 Documentação Adicional

- [API Documentation](../crowdfunding-backend/README.md)
- [Frontend Guide](../crowdfunding-frontend/README.md)
- [Deployment Guide](./docs/DEPLOYMENT.md)
- [Contributing Guide](./docs/CONTRIBUTING.md)

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/amazing`)
3. Commit suas mudanças (`git commit -m 'Add amazing feature'`)
4. Push para a branch (`git push origin feature/amazing`)
5. Abra um Pull Request

## 📄 Licença

MIT

---

**Desenvolvido por [Matheus](https://github.com/macmatheus)** 💪
