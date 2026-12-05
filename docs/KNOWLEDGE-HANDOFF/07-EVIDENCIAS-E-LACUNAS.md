# 07 — Evidências, lacunas, riscos e reconciliação

> Auditoria documental em 05/12/2026. Datas de commits em UTC. U = Universal Build; K = Kotlin Master; Q = QR Studio. Referências E## e C## resolvidas em 07; REQ, ADR e BL são índices novos, não números históricos. Conteúdo ordenado por origem temporal e dependência; prioridades operacionais em 04. Não é autorização de implementação.

## 1. Fontes e cobertura
ACESSADO: as três árvores main não truncadas, HEADs, branches, PRs abertas, issues abertas, releases consultadas, histórico Git de main (paginação em 11), documentação Markdown e licenças listadas em 10, configurações e arquivos-chave de arquitetura/workflows, runs identificados. Revisão foi leitura documental e amostras/trechos relevantes do código, não auditoria de cada linha de cada commit. 34 Markdown na main (7 K, 8 Q, 19 U incluindo licenças de terceiros) + 2 LICENSE sem extensão. Todos foram buscados no remoto; alguns textos extensos foram analisados por headings/seções e evidência histórica, sem declarar revisão exaustiva de cada linha. Os documentos originais permanecem acessíveis por link imutável; não replicar conteúdo privado ou segredos em U. 

REFERENCIADO: conversas de concepção e etapas novembro/primeiros testes segundo docs; capturas/banner/Native e usuário, run IDs antigos. Parte do chat atual acessível (04–05/12); não há permalinks de mensagens nem arquivos originais para todos os relatos. 
INDISPONÍVEL: export integral de conversas, todos os anexos, APK instalado/certificado independente, acesso autenticado ao AdMob/Play/Pages real, segredos e backups, branch protection admin se conector sem permissão. Consulta tags rejeitada pelo endpoint disponível; não declarar ausência de tags. Não consultar segredos. 
NÃO VERIFICADO: publicação Play; última versão efetivamente servida no Pages; configuração remota de recompensa/consentimento; regressão física AUD-001–007; AAB assinado final; teste real Flutter/RN/ROMs; causa 3→0. Não reexecutar builds nesta auditoria.

## 2. Registro de fontes documentais (links imutáveis)
- E01 — [U:docs/ARQUITETURA.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/docs/ARQUITETURA.md)
- E02 — [K:README.md](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/d633e306d7762bad14f804ff3c3a1864d33c56e5/README.md)
- E03 — [Q:README.md](https://github.com/sistemacodigolucrativo/QR-Studio/blob/024d7b96b72744550bc1a8b11b5d38c719de1612/README.md)
- E04 — [U:docs/AI-HANDOFF/06-ESTADO-E-RASTREABILIDADE.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/docs/AI-HANDOFF/06-ESTADO-E-RASTREABILIDADE.md)
- E05 — [U:docs/AUDITORIA-FLUXO-2026-11-23.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/docs/AUDITORIA-FLUXO-2026-11-23.md)
- E06 — [U:docs/PROGRESSO-IMPLEMENTACOES.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/docs/PROGRESSO-IMPLEMENTACOES.md)
- E07 — [U:dashboard/README.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/dashboard/README.md)
- E08 — [U:docs/ADMOB-CONFIGURACAO.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/docs/ADMOB-CONFIGURACAO.md)
- E09 — [Q:docs/ADMOB-NATIVO.md](https://github.com/sistemacodigolucrativo/QR-Studio/blob/024d7b96b72744550bc1a8b11b5d38c719de1612/docs/ADMOB-NATIVO.md)
- E10 — [U:AGENTS.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/AGENTS.md)
- E11 — [Q:PRIVACY_POLICY.md](https://github.com/sistemacodigolucrativo/QR-Studio/blob/024d7b96b72744550bc1a8b11b5d38c719de1612/PRIVACY_POLICY.md)
- E12 — [U:docs/ASSINATURA-E-PLAY-STORE.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/docs/ASSINATURA-E-PLAY-STORE.md)
- E13 — [U:docs/AI-HANDOFF/07-CHECKLISTS-E-RUNBOOK.md](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/docs/AI-HANDOFF/07-CHECKLISTS-E-RUNBOOK.md)
- E14 — [K:docs/COMPATIBILIDADE-E-TESTES.md](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/d633e306d7762bad14f804ff3c3a1864d33c56e5/docs/COMPATIBILIDADE-E-TESTES.md)
- E15 — [U:.github/workflows/deploy-pages.yml](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/.github/workflows/deploy-pages.yml)
- E16 — [Q:config/universal-build-admob.json](https://github.com/sistemacodigolucrativo/QR-Studio/blob/024d7b96b72744550bc1a8b11b5d38c719de1612/config/universal-build-admob.json)
- E17 — [K:config/universal-build-admob.json](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/d633e306d7762bad14f804ff3c3a1864d33c56e5/config/universal-build-admob.json)
- E18 — [Q:core/ads/src/main/java/br/com/universalbuild/core/ads/CoinLedger.kt](https://github.com/sistemacodigolucrativo/QR-Studio/blob/024d7b96b72744550bc1a8b11b5d38c719de1612/core/ads/src/main/java/br/com/universalbuild/core/ads/CoinLedger.kt)
- E19 — [Q:core/ads/src/main/java/br/com/universalbuild/core/ads/AdMobRuntime.kt](https://github.com/sistemacodigolucrativo/QR-Studio/blob/024d7b96b72744550bc1a8b11b5d38c719de1612/core/ads/src/main/java/br/com/universalbuild/core/ads/AdMobRuntime.kt)
- E20 — [U:dashboard/admob-config.js](https://github.com/sistemacodigolucrativo/Universal-Build/blob/4282c86ddbb08bfcc5eddb311046785fff5b2496/dashboard/admob-config.js)

Fontes restantes e suas versões ordenadas por data em 10/11. As referências a docs antigos são evidências do que foi documentado, não prova de que o texto permanece correto.

## 3. Mensagens do proprietário (origens temáticas, sem IDs fabricados)
| ID | Data/período | Registro fiel ou descrição | Qualidade |
|---|---|---|---|
| C01 | 04/12 | Exigiu APK PROD para teste físico; reclamou de build de teste; debug não é homologação | Relato/instrução no chat histórico |
| C02 | 04/12 | Cada Rewarded voluntário +1 Coin; exemplo futuro 10 Coins/10 QR, não cobrança ativa | Relato de solicitação anterior |
| C03 | 04/12 | Confirmou saldo 1, 2, 3 e persistência, solicitou contraste pontual; App Open “Aprovado” | Relatado pelo usuário/registro de conversa anterior |
| C04 | 04/12 | Captura Native, saldo 0 vs 3 anteriormente e cabeçalho em status bar | Registro anterior; causa não estabelecida |
| C05 | 04/12 | “Configurei este Intersticial premiado como da do 5 moedas. Acho que vai dar conflito.”; “Então aplica a correção” | Instrução histórica disponível; metadado 1 5Coin não prova configuração remota atual |
| C06 | 04/12 | “Sim o saldo aumentou exatamente cinco. O saldo é persistente.” | Relatado diretamente pelo usuário, não log independente |
| C07 | 04/12 | “Atualize toda a documentação, documentação de progresso etc” e perguntou se remoto | Instrução direta |
| C08 | 04/12 | “Inicie” auditoria técnica; questionou branches dispersas; “Então faça com muito cuidado de forma cirúrgica para não causar regressão ou bugs no código.” | Instrução direta |
| C09 | 04/12 | “Então já tá tudo consolidado na main? Se não estiver eu preciso que faça essa consolidação” | Autorização expressa para aqueles merges, não publicação/exclusão |
| C10 | 05/12 | Protocolo mestre de handoff, salvar remoto e cronologia | Instrução direta; exceção documental ao não alterar repos |

## 4. Evidências técnicas em ordem cronológica
| Data | Evento | Prova |
|---|---|---|
| 20/11 | U base e K estrutural | [U 1fb7faedddcf](https://github.com/sistemacodigolucrativo/Universal-Build/commit/1fb7faedddcfe0d1937589ec21da1b682a1b5e07); 11; E01/E02 |
| 21/11 | U configs e console; handoff; K/Q promoção | [U#5](https://github.com/sistemacodigolucrativo/Universal-Build/pull/5), [U#7](https://github.com/sistemacodigolucrativo/Universal-Build/pull/7), [U#6](https://github.com/sistemacodigolucrativo/Universal-Build/pull/6), [K#12](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/pull/12), [Q#6](https://github.com/sistemacodigolucrativo/QR-Studio/pull/6), [Q#7](https://github.com/sistemacodigolucrativo/QR-Studio/pull/7); [U run 44926916377](https://github.com/sistemacodigolucrativo/Universal-Build/actions/runs/44926916377) Pages success histórico, não deploy final |
| 23/11 | U fluxo, keygen, assinatura, Pages | [U#10](https://github.com/sistemacodigolucrativo/Universal-Build/pull/10) merged 2a1ae1d8110fe11f997400dedfca7d1eb9efd2cc; [U#11](https://github.com/sistemacodigolucrativo/Universal-Build/pull/11) merged fdcc3a6befa7260ba0a3fa5cc919a722ce5395e1; [U#12](https://github.com/sistemacodigolucrativo/Universal-Build/pull/12) merged bd9a7fb4ef8fd0fa18ae8b34d49b761e3f434690; [U#13](https://github.com/sistemacodigolucrativo/Universal-Build/pull/13) merged ca7a7be9aa682bf398053017ef4eace31c782f1c. PRs verificadas; não supor ancestrais dos heads squash. |
| 04/12 | Banner, Interstitial | [K#13](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/pull/13), [Q#14](https://github.com/sistemacodigolucrativo/QR-Studio/pull/14), [Q run 47288814140](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47288814140) (histórico E06) |
| 04/12 | Rewarded e contraste | [Q run 47296723780](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47296723780), [Q run 47300179405](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47300179405) (histórico E06) |
| 04/12 | App Open | [Q run 47304499101](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47304499101); artifact 15826355794 (histórico E06) |
| 04/12 | Native | [Q run 47312715156](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47312715156); artifact 15829593465 (histórico E06) |
| 04/12 | RI +5 | [K 7c58e423501a](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/commit/7c58e423501a03f6fcf272d2e68ccb896d9aec4b), [Q a6770f127e33](https://github.com/sistemacodigolucrativo/QR-Studio/commit/a6770f127e33949a26417bdcdfe6567e334dc811); [Q run 47320241445](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47320241445) success confirmado nesta rodada; artifact 15833306373 registrado anteriormente; C06 |
| 04/12 | Candidata e APK PROD final de regressão | [Q run 47347891127](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47347891127) success confirmado, source a656692e55c47de3cc82d032228f26b2b2c4ea58; artifact 15848526601 registrado antes, não reinspecionado binário. Anterior apenas à formatação; não declarar homologação física. |
| 04/12 | Merge preservando histórico | [K#19](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/pull/19) fb4aff99d0668bbef0b8b50b65858460945fdf5f; [Q#20](https://github.com/sistemacodigolucrativo/QR-Studio/pull/20) 62a35b9c00d0159788e5c45f2cca6b083337bb59; [U#18](https://github.com/sistemacodigolucrativo/Universal-Build/pull/18) db88420438d8eed8c46d944163ebbb5d3e2fdd6d. Árvores iguais às candidatas conforme consulta anterior; HEADs atuais 00. |
| 05/12 | CI pós-merge + docs confirmado | Tabela abaixo; sem nova execução iniciada voluntariamente nesta auditoria |

### Execuções pós-merge consultadas diretamente nesta auditoria (completed/success)
| Repo | Merge funcional | Gates pós-merge | Gate no HEAD documental pré-handoff |
|---|---|---|---|
| K | fb4aff99d066 | [K run 47390751820](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/actions/runs/47390751820), [K run 47390752362](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/actions/runs/47390752362) | [K run 47391172219](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/actions/runs/47391172219) |
| Q | 62a35b9c00d0 | [Q run 47390768522](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47390768522), [Q run 47390769291](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47390769291) | [Q run 47391228954](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47391228954) |
| U | db88420438d8 | [U run 47390784889](https://github.com/sistemacodigolucrativo/Universal-Build/actions/runs/47390784889) | [U run 47391302323](https://github.com/sistemacodigolucrativo/Universal-Build/actions/runs/47391302323) |

Cinco runs candidatos previamente confirmados: [K run 47348459773](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/actions/runs/47348459773), [K run 47348460348](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/actions/runs/47348460348), [Q run 47348481168](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47348481168), [Q run 47348481962](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47348481962), [U run 47348321188](https://github.com/sistemacodigolucrativo/Universal-Build/actions/runs/47348321188). CI compila AndroidTest, não prova teste instrumental em dispositivo. 52/52 arquivos core idênticos conforme comparação SHA nos HEADs consolidados; conferir de novo após escrita. Release list vazia em três repos consultados, não implica ausência de deploy Play. Histórico Git detalhado 11.

## 5. Reconciliação de contradições
| Anterior | Posterior/evidência | Vigente e efeito | Esclarecimento necessário |
|---|---|---|---|
| U docs dizem painel não cria keystore | U#10/#12 código de geração/automação | Motor gera chave inicial e Secrets via fluxo específico; browser não assina AAB local | Verificar uso autenticado BL-001/004 |
| U#9 correção em branch não mesclada | U#10 merged incorpora solução conforme E04/E05; #9 ainda aberta e não ancestral | Não mesclar repetido; revisão de diff | BL-015 |
| U#14 proposta stepper | Não há merge confirmado | Draft, não requisito aprovado | BL-015 |
| Docs QR MVP/Ads em PR | Q#6/#7, K#12 mescladas 21/11 | Código base main | Nenhum para integração inicial |
| Banner teste/produção sem exibição | Banner corrigido e aprovado 04/12 | Q live, Base off | Regressão física após UMP |
| Debug para testar no Android | Proprietário exige APK PROD assinado | Debug somente CI/diagnóstico, prodRelease físico | Não confundir staging debug |
| Só Banner ativo na main, quatro/cinco/seis em branches | Três merges finais e JSON atual E16/E17 | Seis em main, Base off | Docs legados são históricos |
| RI +1 / nenhum outro formato concede | Autorização +5, C05/C06 e commits | +1 comum/+5 RI; sem outras recompensas | Confirmar painel remoto 5/Coin |
| Saldo persistente vs Native screenshot 0 | C06 confirma persistência posterior | Persistência local testada na versão anterior, não causa do 3→0 | BL-007; não presumir desinstalação |
| Frequência só memória, UMP/cache e barra pendentes | AUD-001–007 incorporados, CI aprovado | Implementado e testado unit/CI; regressão física pendente | BL-006/008/009 |
| 46/46 ou 36/36 core nos snapshots | 52/52 na main | Contagem atual 52; não reimplementar | Recontar a cada core |
| Aguardar merge/homologação antes da main | C09 autorizou merge; CI verde | Código consolidado; física correções e AAB final pendentes | Não transformar autorização de merge em deploy |
| Pages automático por push | E15 workflow_dispatch main | Manual, não publicar automaticamente | BL-011 |
| Docs chamam CI pós-merge pendente | Consulta 05/12 success nos 8 runs (5+3) | CI aprovado até snapshot; novos docs podem acionar CI | Não confundir com publicação |
| Protocolo diz não alterar repos | Pedido explícito salvar documentação remoto | Exceção somente .md; código/configs/branches/deploy não autorizados | Decisão de organização ADR-017 |

## 6. Registro de risco e dívida técnica (ordem temporal)
| ID | Data/origem | Severidade | Risco e impacto | Componente/evidência | Mitigação/estado |
|---|---|---|---|---|---|
| R-001 | 20–23/11 | Alta | PAT localStorage, sessão/XSS e escopos; chaves/backup perdidos | U E05 E07 E12 | BL-001; risco aberto, OAuth proposta |
| R-002 | 20–23/11 | Média | API rate limit, ZIP/árvore incompleta, overwrite YAML | U E01 E05 | BL-002/005; limites documentados |
| R-003 | 21/11 | Média | Workflow @main mutável, futuros builds mudam motor | U/K/Q E04 | BL-018; pin não decidido |
| R-004 | 21–23/11 | Média | Download depende de login/expiração; progresso não Gradle; UI não comprovada | U E05 | BL-004; CI não prova browser |
| R-005 | 23/11 | Alta | Artefato unsigned confundido com publicável; assinatura chave incorreta | E12 | BL-012, validar certificado, não gerar nova chave |
| R-006 | 04/12 | Alta | UMP/caches e tráfego inválido/políticas, variantes Debug | AUD-001/002/006 | BL-006/010; correções integradas, validação física/conta pendente |
| R-007 | 04/12 | Alta | Recompensa remota divergente, saldo 3→0 e ausência de antifraude/backup | CoinLedger, C04–06 | BL-007/010/016; sem atribuir causa |
| R-008 | 04/12 | Média | Fullscreen/lifecycle, frequência store apply assíncrono, reboot/visibilidade Native | AUD-003–005 | BL-008; timestamp monotônico conservador, não garante gravação em kill abrupto; não mede posição exata scroll |
| R-009 | 04/12 | Média | Status bar/IME/contraste/ROM/acessibilidade | AUD-007 | BL-009/013; não homologado fisicamente |
| R-010 | 04/12 | Alta | Publicação não autorizada/Play sem critérios | U deploy-pages e política Q | BL-011/012; deploy manual; gate externo |
| R-011 | 04/12 | Média | PRs antigas divergentes/Dependabot, reintroduzir bugs se merge automático | U#9/#14 Q#8/#13 | BL-014/015; preservar histórico e revisar |
| R-012 | 05/12 | Média | Documentos conflitantes e perda de contexto | fontes 10/11 | Pacote canônico e precedência; novas mudanças incrementais |

## 7. Lacunas e confiança
Alta confiança: HEAD, merge, arquivos/PRs/run success consultados por GitHub; limitada ao snapshot e tipo de prova. Média: decisões e testes antigos documentados e relato do proprietário; preservados sem inferir log independente. Baixa/indefinida: causas, anexos e ambientes não consultados, autorização de propostas. Não verificar políticas externas nesta auditoria histórica: links oficiais E09/E12 são referência para revisão vigente antes de distribuição. Não afirmar conformidade jurídica/Google. A verificação de cada versão de cada branch e artefato binário não integra cobertura; consultar sob demanda.
