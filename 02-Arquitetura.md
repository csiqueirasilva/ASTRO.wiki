# 2. Arquitetura e Migração

## 2.1 Visão de Alto Nível
```
┌──────────────────────────┐
│   ASP.NET Core 8 (Web)   │
│  ┌────────────────────┐  │
│  │Controllers (MVC)   │  │
│  ├────────────────────┤  │
│  │Services / DI       │  │
│  ├────────────────────┤  │
│  │Template Resolver   │  │
│  └────────────────────┘  │
└──────────┬──────────────┘
           │
    Static Assets (wwwroot)
           │
   ┌───────▼────────┐      ┌─────────────────────┐
   │ WebGL JS (lib) │◄────►│ External Executáveis │
   └────────────────┘      │ (DISLIN, marés)      │
                           └─────────────────────┘
```

## 2.2 Componentes Principais

| Área | Detalhes |
| --- | --- |
| **Controllers** | `SiteController`, `ToolsController`, `HorizonsController`. Mantêm rotas idênticas às do Spring Boot. |
| **Serviços** | Implementações para marés (`HtmlTideTableService`), magnetismo (`CliMagneticPdfService`), ephemeris joviana (`LocalJovianEphemerisService`). |
| **TemplateResolver** | Expande templates Thymeleaf legados (`th:include`, `th:replace`, `[[${...}]]`). Garante que o HTML servido bata com produção. |
| **Static Files** | Servidos via `CompositeFileProvider` unindo `wwwroot` e `src/main/resources/static`. WebGL/OBJ/JS permanecem intocados. |
| **Tests** | `TemplateParityTests` com comparação HTML contra produção e allow-list para diferenças intencionais (YouTube embed, ano dinâmico). |

## 2.3 Execução de Científicos
- **Magnetismo (DISLIN)**  
  - CLI: `/opt/declinacao-magnetica/gerar`.  
  - Requer libs `libdislin.so.11`, `libgfortran.so.5`, `libquadmath.so.0`.  
  - Serviço executa em diretório temporário, captura `dislin.pdf`, devolve `application/pdf`.
- **Eventos de marés**  
  - HTML scraping com AngleSharp.  
  - Memoização/Cache a avaliar (pendente).
- **Satélites de Júpiter**  
  - Antiga dependência Horizons substituída por modelo local com elementos keplerianos.  
  - JSON gerado mantém campos `x/y/z` e `vx/vy/vz` esperados no front-end.

## 2.4 Integrações Futuras
- Possível adoção de kernels SPICE para ephemeris (registro em backlog).
- Exposição Swagger após estabilização da paridade.
- Telemetria/health-checks (ver `build-and-ops.md`).

## 2.5 Matriz de Dependências
| Tipo | Dependência | Uso | Observações |
| --- | --- | --- | --- |
| Sistema | DISLIN 11.5 | PDFs de magnetismo | Necessita libs Fortran instaladas. |
| Sistema | libgfortran5 / libquadmath0 | Runtime Fortran | Adicionar ao Dockerfile/devcontainer. |
| NuGet | HtmlAgilityPack, AngleSharp | Parsing HTML (templates, marés) | Já incluídas na solução. |
| JS | `lib/on-daed-js` | WebGL, cálculos astronômicos | Mantidos em sync com submódulos originais. |

---

➡️ Próximo: [3. Guia de Contribuição](03-Guia-de-Contribuicao.md)
