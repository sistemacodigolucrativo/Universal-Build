# 06 — Roadmap e marcos cronológicos

> Auditoria documental em 05/12/2026. Datas de commits em UTC. U = Universal Build; K = Kotlin Master; Q = QR Studio. Referências E## e C## resolvidas em 07; REQ, ADR e BL são índices novos, não números históricos. Conteúdo ordenado por origem temporal e dependência; prioridades operacionais em 04. Não é autorização de implementação.

Não inventar data de concepção anterior aos primeiros commits. Datas da Git em UTC; chat e capturas podem estar em horário local. Ordenação por primeira evidência; eventos de mesmo dia sem hora confiável mantêm sequência documentada. Commit abreviado é localizável no repositório; cronologia completa e links em 11.

| Data | Marco | Objetivo/solicitação | Evidência | Resultado/estado | Impacto |
|---|---|---|---|---|---|
| 20/11 17:03–22:15 UTC | M01 | U criação e motor Android, Pages/assinatura posterior/filtro; K fundação nativa, flavors, integração | U 42efac3ad504, 1fb7faedddcf, 8b5f9b84ef3e, c3739cb3952e, d6f9540cd5aa; K 052032022643/f12df27ea1db | Executado e CI documentado; Android real, Flutter/RN não comprovados | Fundação para novos apps |
| 21/11 | M02 | MVP Q e SDK nativo/contrato JSON; U configs por app e console 2.0; manual handoff | Q#6/#7, K#12, U#5/#7/#6/#8; run 44926916377 Pages anterior | Merge verificado histórico Git; CI e deploy histórico; UI atual não comprovada | K/Q independentes, Base off |
| 21/11 | M03 | Bug build #39 vs #38: seleção run/download; PR #9 | E04; U#9, run 44929158298 | Código em branch testado; #9 permanece aberta; #10 incorporou solução documentada | Não mesclar duplicado |
| 23/11 | M04 | Fluxo simplificado, ZIP autenticado, gerador seguro; histórico/assinatura, automação Secrets, Pages 2 etapas | U#10 2a1ae1d8110f, #11 fdcc3a6befa7, #12 bd9a7fb4ef8f, #13 ca7a7be9aa68; E05 | Merges e código; validação autenticada no aparelho pendente | BL-001/004/012 |
| 23/11–02/12 | M05 | Configurações e YAML do QR atualizados repetidamente; U#14 draft | 11 commits/branches; U#14 | Execução versionada; não inferir conteúdo de cada sessão/teste | BL-015 |
| 04/12 05:57–06:51 UTC | M06 | Banner PROD, consentimento e contrastes/rodapé | K#13 d383af3e8dfa; Q#14 af853418f838 | CI e relato/captura anterior; merge | Base off e Q live; iniciar sequência |
| 04/12 07:06 UTC | M07 | Interstitial em pausa natural, frequência | K#14/Q#15; 47288814140 | Demonstração anterior e CI; intervalo físico incompleto | REQ-021 |
| 04/12 08:02–08:43 UTC | M08 | Rewarded +1, carteira persistente, contraste | K#15/Q#16; 47296723780/47300179405 | Relato de saldo 1→2→3 e persistência, CI | REQ-022–024 |
| 04/12 08:57–09:45 UTC | M09 | App Open quente e contrato opcional, docs | K#16/Q#17/U#15; 47304499101 | Usuário aprovou, CI; 36/36 core no snapshot | REQ-025; não alegar todos cenários |
| 04/12 10:02–10:07 UTC | M10 | Native avançado e contrato; capture Native/balance 0/status bar | K#17/Q#18/U#16; 47312715156 | CI, captura de Native; 3→0 sem causa e UI pendente | REQ-026; BL-007/009 |
| 04/12 10:23–10:53 UTC | M11 | Intersticial Premiado +1 inicial, alterado para +5 | K#18/Q#19/U#17; 47315728714; commit 7c58e423501a/a6770f127e33 | Código + correção autorizada | ADR-012 substituída |
| 04/12 10:54–12:25 UTC | M12 | APK PROD +5, confirmação do usuário e docs sincronizadas | 47320241445; 15833306373; 1253c210e345/98fac5419bf2/e57123cbc95d | CI e relato +5/persistência, 46/46 core | 6/6 demonstrados; não homologação integral |
| 04/12 13:45–13:55 UTC | M13 | Auditoria, integração em candidatas, AUD-001–007, Pages manual, correção Ktlint | K 9b4615fe9e88, Q 9d079e21bdc1, U 681fc8ceaa64; 47347891127 | 5/5 CI candidatos success, APK assinado gerado; física pendente | 52/52 core, sem publicação |
| 04/12 17:47–17:50 UTC | M14 | Autorização explícita e merge das três main; 13 PRs incorporadas, docs | K#19 fb4aff99d066; Q#20 62a35b9c00d0; U#18 db88420438d8; HEADs em 00 | Merge e árvores iguais; CI pós-merge posteriormente success | Fonte oficial main; não retomar branches empilhadas |
| 05/12 | M15 | Auditoria documental mestre, cobertura, matriz, ADR, prompt | REQ-041; pacote e inventário 10/11/12 | Documento salvo quando commit/árvore confirmados; sem nova implementação | Próxima etapa homologação |

## Fases e dependências
| Fase | Planejado | Executado | Validado | Entregue/pendência |
|---|---|---|---|---|
| Fundação U/K | Automação e base nativa | código e CI | Android real; outras stacks não comprovadas | main; BL-003 |
| MVP QR | Produto offline de prova | QR e histórico | CI e uso relatado | main; regressão BL-013 |
| Console/assinatura | Mobile, progresso, downloads, chaves | PRs #5–13 | CI/smoke documentados | main; BL-001/004; #14 proposta |
| Monetização | seis formatos | todos, carteira +1/+5 | versão anterior demonstrada por usuário; CI | main; BL-006–010 |
| Auditoria/consolidação | 13 PRs → 3 integrações | AUD-001–007, merges | CI e árvores | main; físico/AAB ainda não validado |
| Handoff mestre | protocolo atual | pacote documental | verificação remota em 12/entrega | sem implementação |
| Homologação pós-merge | APK PROD main, testes reais, AAB | APK candidato anterior compilado | nova regressão e AAB não comprovados | BL-006–013 |
| Deploy/produção | painel e eventual distribuição | workflow existe | versão implantada e Play não confirmadas | BL-011/012, autorização própria |
| Futuro QR/ecossistema | ideias e melhorias | sem escopo aprovado atual | não validar por hipótese | BL-002/005/014–019 |

Último marco funcional verificado: M14 com pós-merge CI aprovado em 05/12. Próxima recomendação: homologar QR Studio PROD assinado da main, preservando saldo/histórico, e seguir 04. Nenhuma publicação ou implementação adicional é autorizada pelo roadmap.
