# gestao_hospedagem_v2 — pasta de trabalho do Claude

Esta pasta só guarda a configuração das sessões (`.claude/launch.json`, imagens soltas). **O código vive em outros repositórios:**

| Projeto | Repositório GitHub | Branch | Pasta local |
|---|---|---|---|
| UBERHOST V1 (produção, PHP) | `antonioctj/uberhost_gestao_v1` | — | `C:\UBERHOST_v1` |
| UBERHOST V2 (PHP API + React) | `antonioctj/uberhost_gestao_v2` | — | `C:\UBERHOST_v2` |
| PCSP V1 (produção, Sistema de Controle de B.O.) | `antonioctj/pcsp` | `main` | `C:\ANTONIO TAVARES\02 - NEXUS\PROJETOS - PC\Portal BO - v1\pcsp` |
| PCSP V2 (Portal, em desenvolvimento) | `antonioctj/pcsp` | `feature/pcsp-portal` | `C:\ANTONIO TAVARES\02 - NEXUS\PROJETOS - PC\Portal BO - v2\pcsp-feature-pcsp-portal` |

PCSP V1 e V2 são o **mesmo repositório**, só que cada pasta local tem o checkout numa
branch diferente — nunca misturar commits de uma branch na pasta da outra. Detalhes de
deploy, acesso SSH e armadilhas conhecidas (PHP 8.4 padrão vs 8.2 exigido etc.) estão no
`CLAUDE.md` dentro do próprio repositório `pcsp`.

Cada um tem seu próprio `CLAUDE.md` com regras e `docs/conhecimento/` com as decisões técnicas. **Sempre responder em português.**
