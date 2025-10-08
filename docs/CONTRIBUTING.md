# 🤝 Guia de Contribuição

Obrigado por considerar contribuir com o projeto Crowdfunding Platform!

## 📋 Como Contribuir

### 1. Fork e Clone

```bash
# Fork no GitHub, depois:
git clone https://github.com/SEU_USUARIO/crowdfunding-backend.git
git clone https://github.com/SEU_USUARIO/crowdfunding-frontend.git
```

### 2. Criar Branch

```bash
git checkout -b feature/minha-feature
# ou
git checkout -b fix/meu-bugfix
```

### 3. Desenvolver

- Siga os padrões de código do projeto
- Adicione testes quando aplicável
- Mantenha commits atômicos e descritivos

### 4. Commit

Usamos [Conventional Commits](https://www.conventionalcommits.org/):

```bash
git commit -m "feat: adiciona autenticação JWT"
git commit -m "fix: corrige cálculo de meta de campanha"
git commit -m "docs: atualiza README com instruções de deploy"
```

Tipos:
- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Documentação
- `style`: Formatação
- `refactor`: Refatoração
- `test`: Testes
- `chore`: Manutenção

### 5. Push

```bash
git push origin feature/minha-feature
```

### 6. Pull Request

1. Abra PR no GitHub
2. Descreva as mudanças claramente
3. Referencie issues relacionadas
4. Aguarde code review

## 🎯 Padrões de Código

### Backend (Java/Spring Boot)

```java
// ✅ BOM
@RestController
@RequestMapping("/api/campaigns")
public class CampaignController {

    private final CampaignService campaignService;

    @GetMapping
    public ResponseEntity<List<CampaignDTO>> getAll() {
        return ResponseEntity.ok(campaignService.findAll());
    }
}

// ❌ RUIM
@RestController
public class Controller {
    @Autowired
    Service service;

    @GetMapping("/api/campaigns")
    public List getAll() {
        return service.getAll();
    }
}
```

### Frontend (Angular/TypeScript)

```typescript
// ✅ BOM
@Component({
  selector: 'app-campaign-list',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './campaign-list.component.html'
})
export class CampaignListComponent implements OnInit {
  campaigns = signal<Campaign[]>([]);

  constructor(private campaignService: CampaignService) {}

  ngOnInit(): void {
    this.loadCampaigns();
  }

  private loadCampaigns(): void {
    this.campaignService.getAll()
      .subscribe(campaigns => this.campaigns.set(campaigns));
  }
}

// ❌ RUIM
@Component({...})
export class CampaignListComponent {
  campaigns: any;

  constructor(private service: any) {
    this.service.getAll().subscribe(data => {
      this.campaigns = data;
    });
  }
}
```

## 🧪 Testes

### Backend

```bash
./mvnw test
```

### Frontend

```bash
npm test
```

## 📝 Documentação

- Atualize README quando adicionar features
- Documente APIs com Swagger/OpenAPI
- Adicione comentários em código complexo

## 🐛 Reportar Bugs

Abra uma issue com:

1. **Descrição clara** do problema
2. **Passos para reproduzir**
3. **Comportamento esperado**
4. **Comportamento atual**
5. **Screenshots** (se aplicável)
6. **Ambiente** (SO, versões, etc.)

## 💡 Sugerir Features

Abra uma issue com:

1. **Descrição** da feature
2. **Problema que resolve**
3. **Solução proposta**
4. **Alternativas consideradas**

## ✅ Checklist do PR

- [ ] Código segue os padrões do projeto
- [ ] Testes passando
- [ ] Documentação atualizada
- [ ] Commits seguem Conventional Commits
- [ ] Branch atualizada com main
- [ ] Sem conflitos

## 🚀 Setup Local

### Backend

```bash
cd crowdfunding-backend
./mvnw spring-boot:run
```

### Frontend

```bash
cd crowdfunding-frontend
npm install
npm start
```

### Banco de Dados

```bash
cd crowdfunding-infra
docker-compose up -d mysql
```

## 📞 Contato

Dúvidas? Abra uma discussion no GitHub!

---

**Obrigado pela contribuição!** 💪
