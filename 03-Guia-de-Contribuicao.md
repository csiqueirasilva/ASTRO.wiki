# 3. Guia de Contribuição

## 3.1 Organização do Repositório
- `dotnet/` — solução .NET 8 (`Astro.Web`, `Astro.Domain`, `Astro.Tools`, `tests/`).
- `src/main/resources/templates` — HTML original (Thymeleaf) utilizado pelo TemplateResolver.
- `src/main/resources/static` — assets estáticos (JS, CSS, OBJ).
- `docs/` — documentação técnica; este wiki vive em `docs/wiki`.
- `external-dependencies/` — executáveis e dados científicos (marés, DISLIN, etc.).

## 3.2 Fluxo de Trabalho
1. Crie uma branch descrevendo o escopo (`feature/ephemeris-spice`, `fix/magnetismo-year`).
2. Faça as alterações com commits atômicos e mensagens claras.
3. Atualize a documentação pertinente (docs/ e wiki).  
4. Execute `dotnet test` antes de abrir PR.
5. Registre itens relevantes no backlog (seção 4) quando necessário.

## 3.3 Padrões de Código
- **C#**  
  - Use `implicit usings` do .NET 8 (já habilitados).  
  - Prefira `record`/`init` para DTOs imutáveis.  
  - Sempre injete dependências via construtor e registre serviços no `Program.cs`.
- **JavaScript/HTML**  
  - Evitar reformatar HTML legado; mudanças cosméticas impactam parity tests.  
  - Js inline: seguir padrão IIFE + uso de `const`/`let` quando compatível.
- **Shell/Docker**  
  - Scripts devem documentar dependências (ex.: pacotes apt necessários).

## 3.4 Testes
- `dotnet test` — obrigatório. O suite inclui:
  - Paridade HTML com produção (`TemplateParityTests`).
  - (Em desenvolvimento) testes de endpoints críticos.
- Para validar DISLIN/marés manualmente:
  ```bash
  curl -o out.pdf "http://localhost:5555/pdf/dados-magneticos.pdf?ano=2024.5&tipo=1"
  ```

## 3.5 Comandos Úteis
```bash
# Restaurar e compilar
dotnet restore
dotnet build

# Executar solução
dotnet run --project dotnet/Astro.Web/Astro.Web.csproj

# Executar parity tests isoladamente
dotnet test tests/Astro.Web.Tests/Astro.Web.Tests.csproj --filter TemplateParityTests
```

## 3.6 Boas Práticas
- Escreva comentários curtos para trechos complexos (não repetir o óbvio).
- Sempre documente decisões não triviais em `docs/migration-log.md`.
- Para mudanças no front-end, capture evidências (screenshots, HAR) e anexe ao PR.
- Mantenha integridade dos executáveis em `external-dependencies` (não versionar binários alternativos sem validação).

---

➡️ Próximo: [4. Backlog e Roadmap](04-Backlog.md)
