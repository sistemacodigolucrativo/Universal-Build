# Universal Build — Manual de continuidade para IAs e desenvolvedores

**Entrada documental vigente — 05/12/2026:** consulte o [Knowledge Handoff mestre](https://github.com/sistemacodigolucrativo/Universal-Build/blob/main/docs/KNOWLEDGE-HANDOFF/00-LEIA-PRIMEIRO.md) e o [prompt autônomo de retomada](https://github.com/sistemacodigolucrativo/Universal-Build/blob/main/docs/KNOWLEDGE-HANDOFF/09-PROMPT-DE-RETOMADA.md). O pacote reúne U/K/Q, requisitos, decisões, backlog, arquitetura, cronologia e evidências; as três main foram consolidadas em 04/12, e os checks pós-merge foram confirmados success em 05/12. As seções antigas deste documento são preservadas como referência histórica; em caso de conflito use o pacote, o código e o estado real do GitHub. Não confundir CI/merge com homologação física ou deploy. Este manual é legado, preservado integralmente. O índice cronológico e as revisões originais estão nos documentos 10–11 do novo pacote.

**Estado vigente (04/12/2026):** `main` dos três repositórios consolidada. Universal Build PR [#18](https://github.com/sistemacodigolucrativo/Universal-Build/pull/18), Base Kotlin #19, QR Studio #20. Seis formatos integrados, 52/52 core idênticos, AUD-001 a AUD-007 incorporados, CI candidato aprovado. A fonte definitiva é `main`, não as branches anteriores. Pages somente manual na main; nenhuma publicação autorizada ou disparada. Regressão física, AAB assinado e conformidade continuam pendentes. Os snapshots anteriores são históricos. [Progresso](../PROGRESSO-IMPLEMENTACOES.md).

**Consolidação controlada (04/12/2026):** branch candidata `integration/admob-final`, PR [#18](https://github.com/sistemacodigolucrativo/Universal-Build/pull/18), seis formatos preservados. Proposta de deploy Pages somente manual (`workflow_dispatch`), restrito à main; main atual ainda não recebeu a mudança. Não disparar publicação sem autorização. Base/QR em PRs #19/#20, AUD-001 a AUD-007 implementados e regressão pendente. Ver registro de progresso vigente; demais snapshots são históricos. [Progresso](../PROGRESSO-IMPLEMENTACOES.md).

**Snapshot vigente em 04/12/2026:** [Progresso e últimas implementações](../PROGRESSO-IMPLEMENTACOES.md). Seis formatos demonstrados no QR Studio; Rewarded +1, Intersticial Premiado +5 Coins e persistência confirmada. Base off, QR live, 46/46 core idênticos, CI 8/8 nos HEADs auditados. Banner consolidado; cinco etapas Android e três extensões do painel em PRs empilhadas, sem merge/deploy. Branch funcional `implementation/admob-rewarded-interstitial`. A etapa seguinte é auditoria de regressões/conformidade e consolidação autorizada. Os registros anteriores são históricos.

**Último APK PROD:** [47320241445](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47320241445), artifact 15833306373. Antes de retomar, verificar estado GitHub e pendências; homologação física sempre prodRelease assinado com dispositivo de teste AdMob, debug apenas CI/diagnóstico. Nenhum merge ou publicação nesta atualização.

**Auditoria inicial: 21/11/2026.** Esta é a porta de entrada permanente do ecossistema Universal Build + Kotlin Master. Seu objetivo é permitir que uma nova IA identifique corretamente os repositórios, compile e teste projetos Android e opere releases sem depender do histórico de uma conversa.

**Importante:** este conjunto é versionado, mas não é atualizado automaticamente quando alguém faz commits em outros repositórios. Toda retomada deve verificar HEAD, PRs e runs atuais. Nenhuma documentação garante, por si só, a completude do histórico do projeto.

## Comece aqui — ordem de execução

| Arquivo | O que responde |
|---|---|
| [AGENTS.md na raiz](../../AGENTS.md) | Normas de segurança e checklist obrigatório para agentes |
| [Progresso e últimas implementações](../PROGRESSO-IMPLEMENTACOES.md) | Snapshot atual de três repos, 6/6 formatos, Coins +1/+5, PRs, CI, artifacts, pendências e retomada |
| [01 — Ecossistema](01-ECOSSISTEMA.md) | Responsabilidades, relações, diretórios e fonte da verdade |
| [02 — Kotlin Template](02-KOTLIN-TEMPLATE.md) | Derivar app com `Use this template`, adaptar arquitetura e integrar features |
| [03 — Desenvolvimento e builds](03-DESENVOLVIMENTO-E-BUILDS.md) | Console, parâmetros, CI, Android Gradle, troubleshooting inicial |
| [04 — Produção e Play](04-PRODUCAO-E-PLAY.md) | Assinatura, release, segurança e publicação na loja |
| [05 — AdMob](05-ADMOB.md) | Contrato entre console e app, modos, formatos, consentimento e estágio atual |
| [06 — Estado e rastreabilidade](06-ESTADO-E-RASTREABILIDADE.md) | Retrato datado de branches, PRs, limites de evidência e registro de trabalho |
| [07 — Checklists e runbook](07-CHECKLISTS-E-RUNBOOK.md) | Gates, recuperação e atualização contínua da memória de projeto |

## Documentação original (manter como fonte complementar)

- [Console atualizado: AdMob por branch, toasts, progresso e downloads](../CONSOLE-UX-ADMOB-PROGRESSO.md) — implementação mesclada à `main` em 21/11/2026; validar último deploy do GitHub Pages.
- [README geral](../../README.md), [arquitetura original](../ARQUITETURA.md), [mapeamento funcional](../MAPEAMENTO-FUNCIONAL.md), [assinatura e Play Store](../ASSINATURA-E-PLAY-STORE.md), [manual do console](../../dashboard/README.md).
- [README do Kotlin Master](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/main/README.md), [arquitetura Kotlin](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/main/docs/ARQUITETURA.md), [integração](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/main/docs/INTEGRACAO-UNIVERSAL-BUILD.md), [compatibilidade](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/main/docs/COMPATIBILIDADE-E-TESTES.md). O Kotlin Master é **privado**; o leitor precisa ter acesso autorizado.
- Código operacional: [workflows](../../.github/workflows/), [templates](../../templates/), [scripts](../../scripts/), [testes](../../tests/), [dashboard](../../dashboard/).

## Definições obrigatórias

- **Implementado**: código existe em branch/commit nomeado. Não equivale a pronto para o usuário.
- **CI aprovado**: checks relacionados àquele commit concluíram com sucesso; não prova experiência real em aparelho.
- **Implantado**: funcionalidade está na branch/artefato/ambiente acessado pelo usuário, com evidência de deploy.
- **Pronto para publicação**: AAB assinado, configuração do app e políticas conferidas; avaliação Google Play continua externa.
- **Source of truth do aplicativo**: repositório derivado e seu `app-config.properties`; não o Universal Build.
- **Histórico persistente**: Git commits, PRs, docs e Actions; conversas de IA podem acrescentar contexto, não substituem evidências Git.

## Atualização desta memória

Sempre que mudar código ou política: atualizar o manual afetado, o registro no arquivo 06 com data/PR/commit/run e, se houver mudança de contrato, atualizar também a documentação do repositório Kotlin/derivado. Os comandos registrados são exemplos verificados contra o código de 21/11/2026; alterações futuras exigem revalidação.

### Lacunas que não devem ser escondidas

Não há um banco central de requisitos/ADRs sincronizado automaticamente entre repositórios. Não há prova automática de publicação Play, testes em todas as ROMs Android, UI de navegador autenticado ou produção AdMob, sem as evidências correspondentes. Consultar os status atuais antes de garantir qualquer capacidade.
