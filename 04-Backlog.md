# 4. Backlog e Roadmap

## 4.1 Estado Atual
| Situação | Item | Observações |
| --- | --- | --- |
| ✅ | Paridade HTML completa com produção | `TemplateParityTests` cobre todos os WebGL + calendários. |
| ✅ | Ephemeris de satélites de Júpiter | Serviço local substitui Horizons; documentado em `docs/jupiter-satellites.md`. |
| ✅ | PDF de magnetismo (DISLIN) no ASP.NET | Dependências `libgfortran5` e `libquadmath0` instaladas no ambiente. |

## 4.2 Próximos Passos (Prioridade Alta)
| ID | Descrição | Responsável | Status |
| --- | --- | --- | --- |
| HZ-01 | Avaliar substituição do modelo joviano por kernels SPICE (precisão) | — | Aberto |
| OPS-02 | Atualizar Dockerfile/devcontainer com libs Fortran obrigatórias | — | Aberto |
| DOC-03 | Publicar wiki no GitHub oficial (mover arquivos de `docs/wiki`) | — | Aberto |

## 4.3 Itens Planejados (Média)
| ID | Descrição | Notas |
| --- | --- | --- |
| API-04 | Cobrir `/tabua-mares` e `/csv` com testes automatizados | Utilizar test doubles para dados externos. |
| UI-05 | Adicionar captura automática de regressões visuais (Playwright) | Depois que pipeline CI estiver pronto. |

## 4.4 Pendências / Impedimentos
- _Nenhum registrado no momento._

## 4.5 Registro de Decisões (ADR Resumido)
| Data | Decisão | Impacto |
| --- | --- | --- |
| 2025-11-03 | Manter templates Thymeleaf resolvidos em tempo de execução (TemplateResolver) | Minimiza risco de divergência HTML durante a migração. |
| 2025-11-03 | Modelo local para satélites de Júpiter com elementos Keplerianos | Remove dependência da API Horizons descontinuada. |

---

➡️ Próximo: [5. Referências e Anexos](05-Referencias.md)
