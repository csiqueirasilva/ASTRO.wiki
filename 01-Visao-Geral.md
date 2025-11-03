# 1. Visão Geral e Objetivos

## 1.1 Contexto
O ASTRO é um conjunto de ferramentas astronômicas desenvolvido pelo Observatório Nacional e publicado originalmente em 2015, com histórico que remonta a 1987. O projeto atual migra a aplicação web de um stack **Spring Boot 1.3 / Java 8** com Thymeleaf para **ASP.NET Core 8**, preservando rotas públicas, bibliotecas JavaScript WebGL e executáveis científicos (DISLIN, Horizons).

## 1.2 Objetivos da Migração
- **Paridade funcional:** garantir que a versão .NET reproduza o comportamento da aplicação em produção (https://daed.on.br/astro).
- **Manutenção simplificada:** adotar tecnologias suportadas e com tooling moderno (DI nativa, logging, host positivo em containers).
- **Sustentação científica:** reutilizar CLI e dados existentes (tabelas de marés, declinação magnética, modelos de satélites jovianos).
- **Testabilidade:** estabelecer testes automatizados de paridade HTML e endpoints críticos.

## 1.3 Escopo
- Conversão de todos os endpoints web (páginas WebGL, modais, PDFs, CSVs).
- Exposição de APIs internas (`/horizons/...`, `/tabua-mares`, `/csv`) com o mesmo contrato.
- Integração dos executáveis externos (DISLIN, ferramentas de marés).
- Automação de build/teste com `dotnet` e documentação das dependências.

### Fora do escopo nesta fase
- Redesign visual ou atualização das bibliotecas JS (Bootstrap 3, jQuery).
- Reimplementação de executáveis Fortran/CLI em .NET (apenas orquestração).
- Novas funcionalidades consumindo dados adicionais.

## 1.4 Stakeholders
- **Equipe ON/DAED** – mantenedores do conteúdo e das ferramentas científicas.
- **Equipe de migração .NET** – implementa e garante paridade.
- **Usuários finais** – pesquisadores, educadores e estudantes que utilizam o ASTRO.

## 1.5 Comunicação
- Canal primário: issues do GitHub e página de Wiki (esta).
- Reuniões de checkpoint: quinzenais, com ata resumida no backlog.
- Qualquer alerta técnico crítico (ex.: falha em executável externo) deve ser registrado imediatamente na Wiki (seção Backlog/Impedimentos) e no tracker.

---

➡️ Próximo: [2. Arquitetura e Migração](02-Arquitetura.md)
