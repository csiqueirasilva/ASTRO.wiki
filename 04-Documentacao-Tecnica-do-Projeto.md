# 4. Documentação Técnica do Projeto

Esta seção oferece informações para quem deseja reutilizar ou contribuir com o ASTRO.

## 4.1 Requisitos
- **Funcionais:**
  - Servir todas as rotas públicas da versão original (`/`, `/magnetismo-terrestre`, `/tabua-mares`, `/pdf/dados-magneticos.pdf`, etc.).
  - Reutilizar ativos WebGL e bibliotecas JavaScript (`lib/on-daed-js`).
  - Gerar downloads (CSV, PDF) com o mesmo formato usado em produção.
- **Não funcionais:**
  - Compatibilidade com navegadores que suportem WebGL e Bootstrap 3.
  - Disponibilidade de executáveis externos (DISLIN, dados de marés) em ambiente Linux.
  - Execução automatizada de testes de paridade HTML.

## 4.2 Arquitetura
```
ASTRO.Net.sln
 ├─ Astro.Web
 │   ├─ Controllers (SiteController, ToolsController, HorizonsController)
 │   ├─ Services (HtmlTideTableService, CliMagneticPdfService, LocalJovianEphemerisService)
 │   ├─ Views (TemplateWebGl.cshtml, modais)
 │   └─ wwwroot/ (css/js próprios + ponte para assets legados)
 ├─ Astro.Domain (modelos e utilitários compartilhados)
 └─ tests/Astro.Web.Tests (paridade HTML, futuros testes de API)
```
- `TemplateResolver` expande templates Thymeleaf, removendo dependência direta do motor original.
- Static files combinam `wwwroot` com `src/main/resources/static` via `CompositeFileProvider`.

## 4.3 Processos Científicos Integrados
- **Magnetismo Terrestre:** executável `/opt/declinacao-magnetica/gerar` (DISLIN). Requer `libdislin.so.11`, `libgfortran5`, `libquadmath0`. Serviço orquestra criação de PDF temporário.
- **Marés:** scraping HTML (AngleSharp) para obter listas de portos e tábuas.
- **Satélites de Júpiter:** ephemeris local com elementos keplerianos, produzindo JSON idêntico ao antigo Horizons.

## 4.4 Código e Convenções
- C#: nullable habilitado, DI via construtor, logging com `ILogger`.
- JavaScript legado mantido; alterações devem ser mínimas e documentadas.
- Paridade HTML: `TemplateParityTests` comparando conteúdo gerado com https://daed.on.br/astro/, com allow-list para diferenças intencionais (YouTube HTTPS, ano dinâmico “1987-YYYY”).

## 4.5 Build e Execução
```bash
# Restaurar e compilar
dotnet restore
dotnet build

# Executar aplicação
cd dotnet/Astro.Web
dotnet run --urls http://localhost:5555

# Testes
cd ../..
dotnet test
```
- Imagem base sugerida: `mcr.microsoft.com/dotnet/sdk:8.0` com instalação adicional de DISLIN, BellSoft JDK 8, Maven e libs Fortran.
- Ambiente de desenvolvimento (devcontainer) replica dependências de produção.

## 4.6 Pendências Técnicas
- Avaliar uso de kernels SPICE para melhorar precisão de ephemeris joviana.
- Adicionar testes automatizados para `/tabua-mares` e `/csv`.
- Automatizar sincronização da wiki (submódulo → GitHub Wiki).
