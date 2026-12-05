# 00 — Leia primeiro | Knowledge Handoff v1

> Auditoria documental em 05/12/2026. Datas de commits em UTC. U = Universal Build; K = Kotlin Master; Q = QR Studio. Referências E## e C## resolvidas em 07; REQ, ADR e BL são índices novos, não números históricos. Conteúdo ordenado por origem temporal e dependência; prioridades operacionais em 04. Não é autorização de implementação.

## Identidade e objetivo
Um ecossistema para criar, compilar, assinar e monetizar aplicativos Android nativos, inclusive operando pelo celular, sem depender de IDE local. U é orquestrador/console, K é template Kotlin/Compose, Q é produto derivado de validação real (gerador de QR offline). Não são um único repositório. Não confundir com CobraFlux, Android-Master-Boilerplate/WebView ou outros projetos do proprietário.

## Estado de retomada em 05/12/2026
| Projeto | Fonte oficial | HEAD consultado antes do novo pacote | Merge funcional |
|---|---|---|---|
| Universal Build | [main](https://github.com/sistemacodigolucrativo/Universal-Build/tree/main) | 4282c86ddbb08bfcc5eddb311046785fff5b2496 | [U#18](https://github.com/sistemacodigolucrativo/Universal-Build/pull/18) |
| Base Kotlin | [main](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/tree/main) | d633e306d7762bad14f804ff3c3a1864d33c56e5 | [K#19](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/pull/19) |
| QR Studio | [main](https://github.com/sistemacodigolucrativo/QR-Studio/tree/main) | 024d7b96b72744550bc1a8b11b5d38c719de1612 | [Q#20](https://github.com/sistemacodigolucrativo/QR-Studio/pull/20) |

Os três merges de 04/12 têm árvores iguais às candidatas aprovadas; 52/52 blobs em core/ idênticos entre K e Q; 13 HEADs das PRs empilhadas incorporados (três reconhecidas como merged, dez fechadas por substituição). As branches permanecem para auditoria; nenhuma precisa ser reunida para usar os seis formatos. Cinco checks de consolidação e cinco checks pós-merge funcionais confirmados; três gates dos HEADs documentais também success. Ver 07 para runs e limites. Novos commits deste handoff mudarão o HEAD, não a fonte funcional; verificar novamente.

- K: off, sem IDs comerciais, seis chaves previstas. Q: live, seis flags ativas. U: seis formatos no código da main, não há comprovação de deploy desta versão do painel.
- Rewarded comum +1 Coin e Intersticial Premiado +5 Coins, saldo único local; sem limite atual de QR, sem resgate ativo. Usuário confirmou as recompensas e persistência na versão anterior às correções finais.
- Último marco tecnicamente confirmado: consolidação na main + CI pós-merge aprovado. APK assinado de regressão [Q run 47347891127](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47347891127) (anterior só ao ajuste de formatação; não é build do HEAD final); homologação física das correções, AAB assinado final, conformidade e validação autenticada do painel ainda pendentes.
- Não há release GitHub nas consultas de releases; publicação Play não verificada. Pages agora só manual e restrito a main. Não confundir publicação de código/docs no Git com deploy.

## Primeira ação da nova IA
Ler 08 e 09, consultar HEAD e checks novamente, conferir BL-006/007/008/009/010/011 e preparar apenas a próxima homologação autorizada: APK prodRelease assinado da main do QR Studio, com chave compatível, aparelho AdMob de teste, sem limpar dados. Não implementar melhorias antigas nem publicar automaticamente. Se não houver ferramenta de dispatch, indicar procedimento no Actions/console ao proprietário; não fabricar resultado. A próxima etapa recomendada não é uma autorização nova de assinatura, merge ou deploy.

## Regras inegociáveis
Ler código real antes de editar. Branch dedicada + PR + CI para código; main somente com autorização expressa. Preservar arquitetura e funções existentes. Base genérica sem IDs comerciais; mudanças core espelhadas e verificadas por SHA, produto em Q. Debug só CI/diagnóstico; teste físico APK PROD assinado. IDs/consentimento apropriados, sem cliques em anúncios próprios, sem credenciais em Git/chat. Não gerar outra chave para app já assinado. Não aprovar publicação por CI. Registrar decisão, execução, evidência e pendência separadamente.

## Índice obrigatório
| Ordem | Documento | Finalidade |
|---|---|---|
| 00 | Este arquivo | Resumo e estado atual |
| 01 | [HANDOFF-MESTRE](01-HANDOFF-MESTRE.md) | Contexto completo e fronteiras |
| 02 | [MATRIZ-DE-REQUISITOS](02-MATRIZ-DE-REQUISITOS.md) | Solicitações e critérios individuais |
| 03 | [REGISTRO-DE-DECISOES](03-REGISTRO-DE-DECISOES.md) | ADRs e substituições |
| 04 | [BACKLOG-CONSOLIDADO](04-BACKLOG-CONSOLIDADO.md) | Única lista de pendências principais |
| 05 | [ARQUITETURA-E-ESTADO-TECNICO](05-ARQUITETURA-E-ESTADO-TECNICO.md) | Módulos, configuração, operação e testes |
| 06 | [ROADMAP-E-MARCOS](06-ROADMAP-E-MARCOS.md) | Cronologia do primeiro registro ao atual |
| 07 | [EVIDENCIAS-E-LACUNAS](07-EVIDENCIAS-E-LACUNAS.md) | Evidência, riscos, contradições, limites |
| 08 | [PROTOCOLO-DE-RETOMADA](08-PROTOCOLO-DE-RETOMADA.md) | Regras e atualização incremental |
| 09 | [PROMPT-DE-RETOMADA](09-PROMPT-DE-RETOMADA.md) | Prompt autônomo para copiar |
| 10 | [INVENTARIO-DOCUMENTAL](10-INVENTARIO-DOCUMENTAL.md) | Todos os documentos da main auditada, ordenados por primeira ocorrência Git |
| 11 | [CRONOLOGIA-GIT](11-CRONOLOGIA-GIT.md) | Histórico Git e branches, PRs e referências |
| 12 | [AUDITORIA-DE-COMPLETUDE](12-AUDITORIA-DE-COMPLETUDE.md) | Revisão cruzada e limites da entrega |

O inventário 10 inclui apêndices 10A–10D com as revisões por documento em ordem crescente. Leia 12 para os limites da revisão cruzada.

Fontes complementares preservadas: [U:docs/PROGRESSO-IMPLEMENTACOES.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/docs/PROGRESSO-IMPLEMENTACOES.md); [U:docs/AI-HANDOFF/README.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/docs/AI-HANDOFF/README.md); [U:AGENTS.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/AGENTS.md). Índice 10 aponta versões originais imutáveis; não apagar/reordenar de forma destrutiva os arquivos históricos. O novo pacote prevalece como guia documental atual, mas código + evidência contemporânea prevalecem sobre texto. Em caso de conflito de intenção, buscar instrução explícita do usuário.
