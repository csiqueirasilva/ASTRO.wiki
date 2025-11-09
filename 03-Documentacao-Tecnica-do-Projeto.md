# 3. Documentação Técnica do Projeto

Esta seção oferece informações para quem deseja reutilizar ou contribuir com o ASTRO.

## 3.1 Requisitos
- **Funcionais:**
  - Servir todas as rotas públicas da versão original (`/`, `/magnetismo-terrestre`, `/tabua-mares`, `/pdf/dados-magneticos.pdf`, etc.).
  - Reutilizar ativos WebGL e bibliotecas JavaScript (`lib/on-daed-js`).
  - Gerar downloads (CSV, PDF) com o mesmo formato usado em produção.
- **Não funcionais:**
  - Compatibilidade com navegadores que suportem WebGL e Bootstrap 3.
  - Disponibilidade de executáveis externos (DISLIN, dados de marés) em ambiente Linux.
  - Execução automatizada de testes de paridade HTML.

## 3.2 Arquitetura
```
ASTRO.Net.sln
 ├─ Astro.Web
 │   ├─ Controllers (SiteController, ToolsController, HorizonsController)
 │   ├─ Services (HtmlTideTableService, CliMagneticPdfService, HorizonsJovianEphemerisService)
 │   ├─ Views (TemplateWebGl.cshtml, modais)
 │   └─ wwwroot/ (css/js próprios + ponte para assets legados)
 ├─ Astro.Domain (modelos e utilitários compartilhados)
 └─ tests/Astro.Web.Tests (paridade HTML, testes de API)
```
- `TemplateResolver` expande templates Thymeleaf, removendo dependência direta do motor original.
- Static files combinam `wwwroot` com `dotnet/Astro.Web/LegacyStatic` via `CompositeFileProvider`.

### 3.2.1 Código Java legado
Todo o código-fonte Java e os artefatos Maven que deram origem ao portal Spring Boot foram preservados somente para referência histórica. Eles foram movidos para `external-dependencies/prior-java-version/` (contendo `pom.xml`, `src/main/resources/java`, `gfx/`, `imgs/`, `orbitas/` e demais recursos gráficos usados pela aplicação antiga). O novo backend .NET não compila nem distribui esses arquivos; qualquer consulta ao legado deve ser feita diretamente nesse diretório arquivado.

## 3.3 Histórico Tecnológico
- **1987 – versão FORTRAN:** sub-rotinas em linha de comando atendiam pesquisadores com cálculos astronômicos básicos.
- **2015 – portal Java/Spring:** reescrita completa em Java 8 com Spring Boot 1.3 e Thymeleaf, oferecendo interface web e orquestrando os executáveis científicos (DISLIN, tábuas de marés).
- **2025 – migração .NET 8:** backend reimplementado em [ASP.NET Core](https://dotnet.microsoft.com/en-us/apps/aspnet); o `TemplateResolver` preserva o markup legado enquanto os componentes Fortran continuam a ser utilizados para cálculos especializados.

## 3.4 Processos Científicos Integrados

##### Magnetismo Terrestre 

Executável `/opt/declinacao-magnetica/gerar` (DISLIN). Requer `libdislin.so.11`, `libgfortran5`, `libquadmath0`. Serviço orquestra criação de PDF temporário.

##### Marés

Scraping HTML (AngleSharp) para obter listas de portos e tábuas.

##### Satélites de Júpiter

Os vetores não são mais integrados “ao vivo”. Um dataset local (`dotnet/Astro.Web/Data/galilean_ephemeris.bin`) armazena posições/velocidades cartesianas em relação ao baricentro de Júpiter, amostradas a cada 1h entre 01/01/2000 e 31/12/2079. Usamos como referência o equador J2000. 

O serviço `LocalJovianEphemerisService` carrega essa tabela e aplica interpolação cúbica de Hermite para responder ao endpoint `/horizons/jupiter-satellites-model`, preservando o contrato JSON (`op = "CARTESIAN"`).

### 3.4.1 Geração do Dataset Galileano
1. **Coleta** – `scripts/build_jovian_ephemeris.py` consulta a API oficial do JPL Horizons para cada lua (IDs 501‑504) e posições do Sol e Terra (IDs: 10, 399) em blocos de 5 anos, usando o passo `'1h'` - essa consulta usa o frame de referência com origem em Júpiter. O script exige acesso HTTPS e, dentro do devcontainer, desabilita a verificação de certificado porque a cadeia TLS do JPL não está pré-instalata.
2. **Formato** – o arquivo `.bin` inicia com o número de tabelas, seguido de blocos `[moonId:int][startJD:double][stepDays:double][count:int][records…]`. Cada registro ocupa seis `float` consecutivos (`x,y,z,vx,vy,vz` em km e km/s). Um `.json` acompanhante descreve o intervalo disponível e a contagem de amostras.
3. **Interpolação em tempo de execução** – `LocalJovianEphemerisService.Table.Sample` procura duas amostras ao redor do JD solicitado e calcula posição/velocidade contínuas via Hermite. A resposta é então convertida para AU e AU/dia na mesma escala que a versão Java utilizava.
4. **Distribuição** – `Astro.Web.csproj` marca os arquivos como `Content Update`, garantindo cópia para `bin/<config>/net8.0/Data`. Se você clonar o repositório e executar a aplicação via `dotnet run`, certifique-se de reconstruir (`dotnet build`) após atualizar o dataset para repopular essa pasta.
5. **Regeração** – executar:
   ```bash
   python3 scripts/build_jovian_ephemeris.py
   dotnet build
   ```
   O primeiro comando substitui os arquivos em `dotnet/Astro.Web/Data/`. O segundo garante que a nova versão seja copiada para o diretório de saída utilizado pelo `dotnet run`.  
   ⚠️ Testes e execução local falharão com `FileNotFoundException` caso `bin/Debug/net8.0/Data/galilean_ephemeris.bin` não exista; a solução é repetir o `dotnet build` (ou `dotnet publish`) depois de gerar/copiar o dataset.

### 3.4.2 Eventos Galileanos: do JEVENT ao JSON estático
O portal Java original calculava os fenômenos de Io, Europa, Ganímedes e Calisto “on demand” chamando o executável **JEVENT** (vide `dotnet/Astro.Web/LegacyStatic/lib/jupiter-satellite-events-json/src/JEVENT.CPP`). Esse programa em C++ é uma reescrita direta do algoritmo descrito por Jean Meeus para predição de trânsitos, eclipses e ocultações das luas galileanas. Em tempo de execução, o backend fornecia a data inicial em UTC, o JEVENT integrava as equações de movimento publicadas por Lieske et al. e devolvia a lista completa de entradas `{início, fim, tipo}` que eram imediatamente renderizadas no front-end.

No modelo atual, o pipeline foi “congelado” e executado offline: o mesmo JEVENT gera, de uma só vez, os arquivos `lib/jupiter-satellite-events-json/export/<ano>.json`, cada um contendo os eventos do ano inteiro em formato Epoch (ms desde 1970-01-01). O front-end simplesmente carrega o JSON correspondente e filtra os registros visíveis para a longitude/latitude selecionadas, sem recalcular a dinâmica das luas no navegador. Essa mudança reduz a dependência de um binário externo em produção e padroniza os resultados científicos (todos os ambientes consomem exatamente os mesmos valores pré-validados). Em resumo, o algoritmo astronômico continua sendo o Meeus/Lieske do JEVENT, mas sua execução passou do caminho “online por requisição” para a etapa de build, com os dados serializados e servidos como ativos estáticos.

## 3.5 Código e Convenções durante conversão de código Java para Dotnet
- C#: nullable habilitado, DI via construtor, logging com `ILogger`.
- JavaScript legado mantido; alterações foram mínimas e documentadas.
- Paridade HTML: `TemplateParityTests` comparando conteúdo gerado com https://daed.on.br/astro/, com allow-list para diferenças intencionais (YouTube HTTPS, ano dinâmico “1987-YYYY”).

## 3.6 Estratégia de Testes
- **Paridade HTML:** `TemplateParityTests` comparam seções da página com a versão em produção. Diferenças intencionais (vídeo do YouTube em HTTPS, ano dinâmico “1987-YYYY”) são normalizadas durante a validação.
- **Ephemeris joviana:** o serviço local utiliza elementos keplerianos; testes conferem limites de datas e formato (`HorizonsResultCollection`). Valores de referência coletados quando a API Horizons estava disponível orientam a revisão numérica.
- **Magnetismo (DISLIN):** execução do binário Fortran é monitorada por logs; testes de fumaça verificam geração de PDFs e dependências (`libgfortran`, `libquadmath`).

## 3.7 Build e Execução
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

## 3.8 Execução em Contêiner e Deploy
- **Assets oficiais:** o diretório `devops/` contém o `Dockerfile` multi-stage (build em `mcr.microsoft.com/dotnet/sdk:8.0`, runtime em `mcr.microsoft.com/dotnet/aspnet:8.0`) e um `docker-compose.yml` com serviço único chamado `astro-web`.
- **Uso local (Development):**
  ```bash
  cd devops
  docker compose up --build
  ```
  No compose atual o serviço roda diretamente com `ASPNETCORE_ENVIRONMENT=Production`, expondo a porta interna `8080`
  para `http://localhost:16160` no host e registrando o contêiner como `astro-web`.
- **Simular produção:** sobrescreva a variável antes de subir o serviço.
  ```bash
  cd devops
  ASPNETCORE_ENVIRONMENT=Production docker compose up --build
  ```
  O binário publicado é o mesmo; o que muda são as configurações carregadas via `appsettings.<Environment>.json`.
- **Publicação futura para um registry:** após garantir que a stack compila, gere a imagem manualmente e publique no repositório desejado (exemplo com GitHub Container Registry).
  ```bash
  # Autenticar no registry (uma vez)
  echo "$GHCR_PAT" | docker login ghcr.io -u <github-user> --password-stdin

  # Build de produção usando o Dockerfile oficial
  docker build -f devops/Dockerfile -t ghcr.io/<org>/astro-web:$(git rev-parse --short HEAD) .

  # (Opcional) marcar como latest
  docker tag ghcr.io/<org>/astro-web:$(git rev-parse --short HEAD) ghcr.io/<org>/astro-web:latest

  # Push
  docker push ghcr.io/<org>/astro-web:$(git rev-parse --short HEAD)
  docker push ghcr.io/<org>/astro-web:latest
  ```
  A mesma estratégia vale para outros registries (ECR, ACR, Docker Hub); basta ajustar `docker login`, o nome da imagem e, se necessário, usar `docker compose -f devops/docker-compose.yml build astro-web` para reutilizar o mesmo contexto/target.
- **Persistência de chaves ASP.NET Data Protection:** para evitar o warning
  `Storing keys in a directory '/root/.aspnet/DataProtection-Keys' that may not be persisted...` o compose monta o volume
  nomeado `astro-data-protection` em `/root/.aspnet/DataProtection-Keys`. Em ambientes orquestrados, mantenha esse volume
  (ou um backend dedicado como Redis/Azure Key Vault) para que cookies e tokens criptografados continuem válidos após
  recriar o contêiner.
- **Dataset obrigatório:** o Dockerfile valida a presença de `dotnet/Astro.Web/Data/galilean_ephemeris.bin` logo após o
  `dotnet publish`. Gere o arquivo com `python3 scripts/build_jovian_ephemeris.py` antes de executar `docker compose up`
  ou o build falhará com `FileNotFoundException`, evitando que a aplicação suba sem as efemérides.
- **Executáveis científicos incluídos:** durante o build containerizado um estágio dedicado compila `CARTA.f` com gfortran,
  instala o runtime do DISLIN (via `.deb` versionado em `external-dependencies/declinacao-magnetica`) junto com as
  dependências nativas (`libgfortran5`, `libquadmath0`, `libxm4`, etc.) e copia todo o diretório resultante para
  `/opt/declinacao-magnetica`. Isso garante que o binário `gerar` e seus arquivos `.DAT` estejam acessíveis ao serviço
  `CliMagneticPdfService`, sem exigir steps manuais após o deploy.
- **Reverse proxy pronto:** o pipeline ASP.NET chama `UseForwardedHeaders()` logo após `UseHsts()` e limpa as listas
  padrão de proxies conhecidos. Assim o aplicativo respeita `X-Forwarded-For`/`X-Forwarded-Proto` enviados pelo seu
  load balancer (Nginx, Traefik, ALB). Ao implantar atrás de um proxy restrito, adicione os IPs de confiança em
  `ForwardedHeadersOptions` para evitar spoofing.

## 3.9 Roadmap Técnico
- **Frontend moderno:** a camada de apresentação herdada mantém arquivos JavaScript monolíticos, sem tipagem ou mecanismos padronizados de estado, o que cria dívida técnica para qualquer evolução. O plano é reescrever cada módulo WebGL como componentes React escritos em TypeScript. Three.js continuará responsável pelo motor 3D, mas passará a ser consumido em hooks específicos, isolando shaders e texturas por pacote. Ferramentas como Vite, ESLint e Prettier serão usadas para garantir builds determinísticos e linting consistente. O impacto esperado é a redução de regressões (graças a tipagem estática) e a possibilidade de reutilizar componentes UI (formularios, sliders, modais) entre os diferentes cenários — algo impossível no código atual. Inicialmente o bundle resultante será servido estaticamente pelo próprio Kestrel no contêiner .NET, preservando a simplicidade operacional; em uma fase posterior avaliaremos a separação em contêineres independentes (frontend e backend) para facilitar escalabilidade horizontal e CDN dedicada.
- **Compartilhamento de contratos:** hoje o backend ASP.NET expõe objetos dinâmicos e cada página os interpreta manualmente. Ao definir schemas TypeScript (ex.: `HorizonsResult`, `JupiterEvent`) e utilizá-los tanto no cliente quanto no servidor (via `ts-json-schema` + `System.Text.Json`), validaremos em compile-time o formato de cada payload. Isso elimina classes duplicadas e impede que campos sejam removidos/acrescentados sem revisão documental. A motivação acadêmica aqui é garantir coerência semântica entre camadas, condição necessária para publicar o pacote como referência para outras instituições.
- **Testes end-to-end:** os atuais testes concentram-se em paridade HTML; inexistem validações funcionais da experiência WebGL. Introduziremos Playwright (ou Cypress) para executar cenários completos: carregar `satelites-jupiter`, aguardar fetches, validar animações mínimas e exportar PDFs/PNGs. Esses testes serão executados contra o backend ASP.NET rodando em contêiner, garantindo que a migração para React não degrade funcionalidades críticas (exportação, sliders, busca). Documentamos essa etapa porque a reescrita de frontend, sem uma suíte de regressão, implica risco científico (valores astronômicos exibidos erroneamente).
- **Integração avançada no backend:** manter C# como camada orquestradora facilita a interoperabilidade com executáveis Fortran, scripts Python e APIs públicas (JPL Horizons, DHN). Para comunicação em tempo quase real com o novo frontend, privilegiar-se-á SignalR, tecnologia nativamente suportada pela Microsoft e integrada ao ASP.NET, reduzindo a necessidade de protocolos adicionais. Também deixamos registrado que existe a possibilidade de incorporar OpenTelemetry + Serilog para observabilidade do pipeline científico (tempo de geração dos PDFs, sucesso das integrações externas) conforme a maturidade da migração; documentar essa intenção alinha os próximos colaboradores que precisarem instrumentar novas integrações.
- **Estratégia de migração:** a transição não ocorrerá em um único corte. Cada cenário (ângulo horário, marés, magnetismo, etc.) será migrado individualmente e publicado lado a lado com a versão legacy. Feature flags definidas no ambiente ASP.NET permitirão habilitar o React apenas para grupos específicos e recolher métricas. Esse procedimento garante continuidade pedagógica (escolas e museus continuam usando a versão conhecida) enquanto valida-se a nova arquitetura. Documentar o processo evita interpretações equivocadas de que o código antigo será descartado abruptamente.
