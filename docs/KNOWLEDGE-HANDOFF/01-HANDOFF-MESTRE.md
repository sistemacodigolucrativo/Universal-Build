# 01 — Handoff mestre

> Auditoria documental em 05/12/2026. Datas de commits em UTC. U = Universal Build; K = Kotlin Master; Q = QR Studio. Referências E## e C## resolvidas em 07; REQ, ADR e BL são índices novos, não números históricos. Conteúdo ordenado por origem temporal e dependência; prioridades operacionais em 04. Não é autorização de implementação.

## 1. Origem, finalidade e limites
Primeiro registro Git acessível de U e K: 20/11/2026; Q: MVP registrado em novembro, promoção em 21/11 (ver 06 e 11). A motivação documentada é tornar a produção Android independente de ambiente local, com automação de infraestrutura compartilhada e template nativo para reutilização, validado com QR Studio. O chat disponível em dezembro contém decisões operacionais, testes relatados pelo proprietário, correções, documentação e autorização de merge. Não há acesso integral garantido às mensagens de concepção, anexos antigos, painel AdMob ou Play Console. Não reconstruir diálogos inexistentes.

| Entidade | Responsabilidade | Não é |
|---|---|---|
| U | Dashboard estático, API GitHub, filtros, configurações versionadas, templates de workflows, CI, build, chave, assinatura e distribuição de artifacts | Template de UI do produto, backend de QR, carteira ou controlador remoto AdMob |
| K | Base nativa Kotlin/Compose, identidade parametrizada, DI, rede, Room, estados, UI/design tokens, módulo ads e tests | App de QR completo, WebView, app já monetizado |
| Q | MVP de QR offline, histórico, compartilhamento texto, identidade própria; prova de uso da Base e da monetização | Cópia sincronizada automaticamente, backend ou leitor QR já pronto |

Separação aprovada/documentada desde novembro (E01–E04). A documentação original identifica K como privado/template e U/Q como públicos na data registrada; visibilidade atual deve ser consultada no GitHub. Não copiar código privado ou dados de conta para projeto público; este pacote consolida conhecimento e links, não segredos nem fontes privadas completas.

## 2. História essencial em ordem cronológica
- 20/11: U v1 com Android Gradle/Flutter/React Native, dashboard, GitHub Actions, APK/AAB, assinatura posterior, filtro Android; K 0.1.0 modular e integração com variantes.
- 21/11: contrato AdMob v1, módulo nativo Next-Gen+UMP, Q MVP e módulo compartilhado integrados; console de AdMob, toasts, branch-aware, passos do Actions, downloads. Handoff operacional antigo e AGENTS. PR UB#9 sobre progresso/download desatualizado permanece aberta, parte da solução incorporada por #10; não duplicar merge.
- 23/11: revisão mobile-first, download ZIP autenticado, chave inicial cifrada, opções avançadas, histórico paginado/seleção de unsigned e automação de quatro Secrets, deploy Pages em duas etapas. PRs U#10–13 mescladas (ver 07); U#14 permanece proposta em draft. Relatos/CI não comprovam uso ponta a ponta do painel por telefone.
- 23/11–02/12: várias alterações de configuração e workflows do QR; não inferir homologação de cada versão por commit.
- 04/12: banner comercial ausente em prod apesar de teste; recuperação UMP e diagnóstico de release, contraste e rodapé; usuário aprova exibição; banner mesclado.
- 04/12, sequência de implementação: Interstitial (três transições naturais, 120s); Rewarded (+1, carteira persistente, ajuste contraste); App Open (retorno quente); Native; Intersticial Premiado inicialmente +1; usuário observou configuração de 5 moedas, autorizou correção +5 e confirmou incremento exato e persistência. Captura Native mostrou 0 vs 3 Coins anteriores, causa desconhecida.
- 04/12: documentação extensa, auditoria de 13 PRs; usuário pediu consolidação em vez de branches dispersas. Criadas candidatas integration/admob-final; AUD-001–007 e proteção Pages; CI com falhas iniciais de formatação corrigidas sem desativar gates. APK PROD assinado compilado. Usuário posteriormente autorizou merge nas main; três merges com histórico integral e 13 HEADs anteriores ancestrais. Dez PRs fechadas como substituídas, três GitHub marcou merged.
- 05/12: auditoria documental atual, main verificadas, CI pós-merge verde. Este pacote substitui snapshots contraditórios como guia de continuidade. Histórico detalhado em 06/11.

## 3. Arquitetura e funcionamento
U é HTML/CSS/JS estático sem backend próprio, usa REST API GitHub e PAT em localStorage até meia-noite local. Lista até 500 repos editáveis e prova Android pela árvore da branch padrão, não pelo nome. Seleciona repo/branch, instala workflows com confirmação, salva config AdMob no Git, define parâmetros, aciona Actions, mostra etapas (não percentagem real do Gradle), logs, histórico e ZIP autenticado do artifact. Assina durante build ou depois, com Secrets do app. Gerador de chave inicial gera PKCS#12, certificado PEM e .ubenc cifrado; recuperação local e automação de Secrets. Não enviar senha ou chave em payload/log. Deploy Pages manual após 04/12. Vercel é alternativa documentada, não comprovação de ambiente. Evidências E01/E05/E07/E12; arquivos e limites em 05.

K e Q usam Compose/MVVM, StateFlow, Koin, Room, Retrofit/OkHttp, design semântico, strings en/pt-BR, flavors dev/staging/prod. Pacote Kotlin estável br.com.universalbuild.kotlinmaster; applicationId distinto por app. Configuração app-config.properties e tools/configure_app.py. K contém contador exemplo; Q usa ZXing, até 1024 bytes UTF-8, histórico Room, abrir/excluir, compartilhar texto; não exporta imagem, não lê câmera. Rede genérica disponível, não há API operacional comprovada para QR ou Coins. Core genérico sem dependência da feature; evitar feature→feature; não modificar funções do produto sem autorização. Ver 05.

## 4. Monetização e economia vigentes
Google Mobile Ads Next-Gen 1.7.0 + UMP 4.0.0; JSON schema 1, off/test/live, IDs por app, flags, cooldown. Os três formatos opcionais appOpen/native/rewardedInterstitial independentes preservam contrato legado no console. K off sem IDs, Q live com seis flags, conferir IDs no próprio JSON (E16/E17). Nenhum segredo/ID comercial duplicado neste pacote. Debug sobrescreve flavor e nunca usa ID comercial; prodRelease live quando configurado. Não modificar apps instalados por salvar JSON; precisa recompilar.

| Formato | Gatilho no QR | Crédito |
|---|---|---|
| Banner | rodapé adaptativo quando elegível | 0 |
| Interstitial | Novo QR Code após resultado, 3 transições, 120s compartilhados | 0 |
| Rewarded | botão voluntário explícito | 1 |
| App Open | retorno quente após 60s, cache, intervalo 300s, não a frio | 0 |
| Native Advanced | conteúdo após histórico, identificação/AdChoices/CTA SDK | 0 |
| Rewarded Interstitial | alternância com comum quando disponíveis; introdução com Pular/Assistir; não substituir ao recusar | 5 |

Cooldown é interno, não requisito universal Google. Cache 55 min onde adotado; gate central de consentimento e geração invalida carregamentos anteriores; coordenação fullscreen e separação 30s (Rewarded voluntário consecutivo preservado); guardas de Activity; store de frequência separado; Native renova no foreground não suprimido, sem retentativa contínua no-fill. Sem contabilizar clique/impressão/recusa. Consentimento autorizado não equivale a autorização de personalização. Necessária validação física após correções.

Carteira CoinLedger/CoinWallet, Long, StateFlow, SharedPreferences privadas universal_coins/balance, inicial zero, persistir antes de emitir saldo, atomicidade/overflow/duplicidade por RewardOnce. trySpend para futuro, sem resgate ativo; exemplo 10 Coins/10 gerações NÃO é política aprovada. Sem dinheiro/transferência/saque/backend/SSV; sem garantir recuperação após desinstalação. Intersticial Premiado promete +5, loga metadados divergentes e honra valor após callback válido. Captura AdMob anterior indicava quantidade 1 e item 5Coin; valor remoto correto 5/Coin a verificar, comum 1/Coin. Não tratar confirmação +5 local como comprovação do painel remoto.

## 5. Estado funcional, restrições e continuidade
A main dos três é fonte oficial, não branch antiga. A existência de commits e CI comprova código versionado e gates executados, não toda experiência física/produção. O último APK de regressão foi assinado via Universal Build, antes apenas do ajuste Kotlin de formatação, e não está homologado fisicamente neste histórico. QR tem relato de seis formatos demonstrados e saldo persistente em versão anterior. Nova homologação inclui consentimento, seis formatos, recusa e fechamento antecipado, frequência, retorno, ausência de inventário, atualização sem perda de dados, barra/IME, funcionalidades QR. AAB assinado final, teste autenticado do painel e política Play/AdMob aguardam gates e autorização. Não confundir app publicada com fonte consolidada.

Base deve ser reutilizada por template sem copiar identidade/IDs. Mudanças genéricas core espelhadas com SHA; CI de ambos. Não introduzir analytics/crash reporting ou backend/economia sem requisito. Sem alterações de produção, deploy, assinatura real, criação/rotação de chave ou merge futuro sem autorização. Manter decisões temporárias em contexto: durante monetização houve pedido para não corrigir UI geral; contraste e safeDrawing foram posteriormente autorizados no escopo específico, não redesign geral.

## 6. Frentes em aberto, fontes e prioridade
Backlog único em 04; não duplicar o checklist antigo. Riscos e contradições em 07. U#9/#14 e Q#8/#13 permanecem abertas; não mesclar automaticamente. Dependabot fora do escopo. Requisitos futuros QR (leitor, imagem, favoritos, tipos, identidade) são roadmap documentado, não autorização atual. OAuth/backend, pin de motor, telemetria e controle remoto de ads são avaliação, não implementação aprovada. Não confundir com outros projetos do usuário. A revisão não consultou integralmente chats/artefatos antigos, binário instalado, conta AdMob, Play Console, sessão real do painel, segredos, cada versão de todas as branches nem políticas externas atuais. Referências formais em 07/10/11; revalidar em cada retomada.
