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

## 4.3 Histórico Tecnológico
- **1987 – versão FORTRAN:** sub-rotinas em linha de comando atendiam pesquisadores com cálculos astronômicos básicos.
- **2015 – portal Java/Spring:** reescrita completa em Java 8 com Spring Boot 1.3 e Thymeleaf, oferecendo interface web e orquestrando os executáveis científicos (DISLIN, tábuas de marés).
- **2025 – migração .NET 8:** backend reimplementado em ASP.NET Core; o `TemplateResolver` preserva o markup legado enquanto os componentes Fortran continuam a ser utilizados para cálculos especializados.

## 4.4 Processos Científicos Integrados
- **Magnetismo Terrestre:** executável `/opt/declinacao-magnetica/gerar` (DISLIN). Requer `libdislin.so.11`, `libgfortran5`, `libquadmath0`. Serviço orquestra criação de PDF temporário.
- **Marés:** scraping HTML (AngleSharp) para obter listas de portos e tábuas.
- **Satélites de Júpiter:** ephemeris local com elementos keplerianos, produzindo JSON idêntico ao antigo Horizons.

## 4.5 Código e Convenções
- C#: nullable habilitado, DI via construtor, logging com `ILogger`.
- JavaScript legado mantido; alterações devem ser mínimas e documentadas.
- Paridade HTML: `TemplateParityTests` comparando conteúdo gerado com https://daed.on.br/astro/, com allow-list para diferenças intencionais (YouTube HTTPS, ano dinâmico “1987-YYYY”).

## 4.6 Estratégia de Testes
- **Paridade HTML:** `TemplateParityTests` comparam seções da página com a versão em produção. Diferenças intencionais (vídeo do YouTube em HTTPS, ano dinâmico “1987-YYYY”) são normalizadas durante a validação.
- **Ephemeris joviana:** o serviço local utiliza elementos keplerianos; testes conferem limites de datas e formato (`HorizonsResultCollection`). Valores de referência coletados quando a API Horizons estava disponível orientam a revisão numérica.
- **Magnetismo (DISLIN):** execução do binário Fortran é monitorada por logs; testes de fumaça verificam geração de PDFs e dependências (`libgfortran`, `libquadmath`).
- **Próximos passos:** incluir regressões automatizadas para `/tabua-mares` e `/csv` com fixtures estáveis.

## 4.7 Build e Execução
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

## 4.8 Pendências Técnicas
- Avaliar uso de kernels SPICE para melhorar a precisão das efemérides jovianas.
- Adicionar testes automatizados para `/tabua-mares` e `/csv`.
- Automatizar verificação de integridade dos executáveis externos (checksums e teste de fumaça em CI).
