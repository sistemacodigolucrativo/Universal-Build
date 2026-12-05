# 05 — Arquitetura e estado técnico

> Auditoria documental em 05/12/2026. Datas de commits em UTC. U = Universal Build; K = Kotlin Master; Q = QR Studio. Referências E## e C## resolvidas em 07; REQ, ADR e BL são índices novos, não números históricos. Conteúdo ordenado por origem temporal e dependência; prioridades operacionais em 04. Não é autorização de implementação.

## 1. Fundação U/K (20/11) e QR (21/11)
Arquitetura real observada em árvores/código e documentos:
```
usuário / browser Android
  -> Universal Build (dashboard estático, REST GitHub, PAT)
       -> repositório selecionado e branch (JSON/commits/workflows)
       -> GitHub Actions (motor reutilizável @main)
       -> APK/AAB artifacts, logs, assinatura/keystore temporária
  -> K (template Android nativo) -> Q ou outro app derivado
app -> feature:home -> core:common / core:ui / core:designsystem
app -> core:network / core:database / core:ads
```
Não há servidor de app/SQL externo confirmado; U não tem backend/banco próprio. GitHub é serviço de autenticação/dados de operação; Ads SDK/Google são integração externa. Não confundir URL exemplo baseApiUrl=https://api.example.org/ com backend operacional. Não inventar VPS, DNS, APIs, migrations remotas, login de usuário final ou perfis.

### Stack auditada
| Componente | Versão observada |
|---|---|
| Java/JDK | 17 |
| Gradle Wrapper | 8.13 |
| AGP | 8.11.1 |
| Kotlin / KSP | 2.1.21 / 2.1.21-2.0.2 |
| Compose BOM / Material3 | 2025.04.01 / Material3 |
| Navigation, Lifecycle | 2.9.0 / 2.9.0 |
| Room / Koin | 2.7.2 / 4.1.0 |
| Retrofit / OkHttp | 2.11.0 / 4.12.0 |
| Coroutines | 1.10.2 |
| Ktlint plugin / Detekt | 12.3.0 / 1.23.8 |
| GMA Next-Gen / UMP | 1.7.0 / 4.0.0 |
| minSdk / targetSdk / compileSdk | 24 / 36 / 36 |
| versão K/Q | 0.1.0, versionCode 1 no snapshot |

Fontes: [K:gradle/libs.versions.toml](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/d633e306d7762bad14f804ff3c3a1864d33c56e5/gradle/libs.versions.toml), [K:settings.gradle.kts](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/d633e306d7762bad14f804ff3c3a1864d33c56e5/settings.gradle.kts), [K:app-config.properties](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/d633e306d7762bad14f804ff3c3a1864d33c56e5/app-config.properties), [Q:app-config.properties](https://github.com/sistemacodigolucrativo/QR-Studio/blob/024d7b96b72744550bc1a8b11b5d38c719de1612/app-config.properties), [Q:core/ads/build.gradle.kts](https://github.com/sistemacodigolucrativo/QR-Studio/blob/024d7b96b72744550bc1a8b11b5d38c719de1612/core/ads/build.gradle.kts). Versões não são recomendações de atualização; revalidar políticas e dependências no momento de release. Não consultar ou reproduzir segredos. Ambos Android declaram namespace br.com.universalbuild.kotlinmaster; K applicationId br.com.universalbuild.kotlinmaster, Q br.com.sistemacodigolucrativo.qrstudio. Flavors dev/staging com sufixo, prod sem sufixo. Base API exemplo; não alterar package ou versionCode arbitrariamente. Licenças Apache-2.0 K/Q; avisos criptográficos de terceiros em U/dashboard/vendor devem ser preservados.

### Mapeamento hierárquico — K e Q
| Área/módulo | Local real | Função/fluxo/dados | Permissão/limites | Validação/pendência |
|---|---|---|---|---|
| App/entrada | app/src/main/java/br/com/universalbuild/kotlinmaster/{MainActivity,MasterApplication,MasterNavigation,HomeDestination}.kt | Application configura DI/Ads; Activity ciclo de vida, tema, carteira, privacidade, banner; NavHost tipado HomeDestination | Sem login/roles de produto comprovados; INTERNET para integrações | BL-006/009/013 |
| Identidade | app-config.properties; tools/configure_app.py; app/build.gradle.kts | Nome, id, versionCode/versionName, iconName, brandColor, SDK, baseApiUrl; validação | HTTPS no editor, não pôr secrets; prod package estável | CI; BL-012 |
| K feature:home | feature/home/.../ui/HomeScreen.kt, HomeViewModel.kt; domain/CounterUseCases.kt, CounterRepository.kt; data/InMemoryCounterRepository.kt; di/HomeModule.kt | Contador demonstrativo, UI/ViewModel/domain/data, memória | Não introduzir lógica QR no template | CI |
| Q feature:home | feature/home/.../ui/{HomeScreen,HomeViewModel}.kt; domain/{QrCodeGenerator,QrHistoryRepository}.kt; data/{ZxingQrCodeEncoder,RoomQrHistoryRepository}.kt; di/HomeModule.kt | Entrada texto/link, trim, vazio/máximo 1024 bytes UTF-8, codificação QR offline, histórico Room, reabrir/excluir, share texto; Novo QR Code gatilho natural | Sem câmera, export imagem, resgate, contas ou backend comprovados | CI; regressão BL-013; propostas BL-017 |
| core:common / ui | core/common/.../UiState.kt; core/ui/.../ScreenStates.kt | Estados comuns loading/vazio/offline/erro, strings localizadas | Genérico, sem dependência de produto | BL-009/013 |
| core:designsystem | core/designsystem/.../theme/{Color,Type,Shape,Dimens,Theme}.kt | Cores semânticas, tipografia, marca, modo claro/escuro; WindowSizeClass | Material You dinâmico opcional, off por padrão; alvo toque 48dp | BL-009/013 |
| core:network | core/network/.../NetworkClientFactory.kt | Retrofit/OkHttp, timeout, BASIC debug, HTTPS | Não supor uso real de API no Q; sem payload logs em prod | Testes quando consumido |
| core:database | core/database/.../MasterDatabase.kt | Room, saved_items, migrations ALL inicial versão 1; Q repositório de histórico próprio | Migrações explícitas e testes, não fallback destrutivo; sem backup remoto confirmado | BL-013 |
| core:ads | [Q:core/ads/src/main/java/br/com/universalbuild/core/ads/AdMobRuntime.kt](https://github.com/sistemacodigolucrativo/QR-Studio/blob/024d7b96b72744550bc1a8b11b5d38c719de1612/core/ads/src/main/java/br/com/universalbuild/core/ads/AdMobRuntime.kt) e demais arquivos abaixo | Configuração/consentimento/formatos/Coins | Base off, QR live; consentimento e aparelho teste | BL-006–010 |
| Qualidade | .github/workflows/ci.yml; tests/; core/ads/src/test; feature/home/src/androidTest | config, lint, testes, ktlint/detekt, APK/AAB | Compilar AndroidTest não é executar; debug interno | BL-013 |

O prefixo ... no mapa acima representa diretórios de package e não uma rota inventada; a árvore real é pesquisável nos SHAs de 11. Room: não inventar relacionamentos ou schema não inspecionado em profundidade. CoinWallet separado de Room e do store de frequência. Não há perfil administrador/loja neste ecossistema.

## 2. Console e infraestrutura (20–23/11, extensões 04/12)
| Área | Arquivo | Fluxo/regra | Aceite e limite |
|---|---|---|---|
| Acesso | dashboard/app.js | Usuário + PAT, sessão local até próxima meia-noite, logout | Metadata/Contents/Actions/Workflows permissões apropriadas; classic PAT pode ser necessário para criação repo. PAT em localStorage é risco. |
| Seleção | dashboard/android-repos.js | Até 500 repos editáveis, checar árvore da branch padrão e estrutura Android | Sem web puro; incompleto/truncado/inacessível oculto com aviso; vazio só aparece com código Android |
| Config/instalação | dashboard/index.html, app.js, templates/android-build.yml/android-sign.yml/android-keygen.yml | Repo/branch; confirmação explícita ao gravar YAML/JSON; parâmetros avançados | Pode sobrescrever YAML personalizado, requer revisão/diff; não confundir branch padrão com selecionada |
| AdMob | dashboard/admob-config.js | schema v1, flags off/test/live, validar regex e demo IDs; extras independentes opcionais | Não controla APK instalado, não concede Coins, não edita painel Google |
| Build | .github/workflows/android-reusable.yml; scripts/detect.sh/build.sh | Detecta Android/Flutter/RN; seleciona flavor e output exato; timeout 55 min | JDK/SDK apropriados, Gradle wrapper; Flutter stable se não fixado; teste real apenas Android confirmado |
| ZIP | scripts/extract_zip.py | navegador até 15 MiB, repo uploads/; extrator 500 MiB/15000 entradas | Não enviar build/node_modules; atenção repo público; projeto maior via Git |
| Progresso | dashboard/build-progress.js, app.js | run atual por dispatch/branch, status jobs/passos, poll histórico; paginação posterior | % de steps não Gradle; log/run correto; não usar artifacts anteriores |
| Download | dashboard/artifact-download.js | link autenticado GitHub, ZIP, extração local | CORS do fetch evitado, autenticação github.com e validade do artifact necessárias |
| Chave | keygen-reusable.yml; scripts/keygen-encrypt.cjs; dashboard/keygen-client.js | Keytool PKCS#12 RSA3072, alias upload; PEM; .ubenc AES-256-GCM, PBKDF2 310000, salt/IV aleatórios | Senha >=20 caracteres conforme fonte; artifact cifrado expira em 7 dias; backup JKS e senha externos; não regenerar chave existente |
| Secrets | dashboard/signing-setup.js/secret-crypto.js; vendor | sealed box crypto_box_seal + BLAKE2b no browser, GitHub public key de Secrets; quatro valores por app | Não persistir senha/chave no localStorage; não sobrescrever chave existente; bibliotecas locais com licenças |
| Pós-assinatura | .github/workflows/sign-reusable.yml; scripts/sign-aab.sh | Run ID e artifact unsigned, keystore temporária, jarsigner; validar bundle | Assinar AAB sem reexecutar código app; não assinar fonte não confiável |
| Hosting | .github/workflows/deploy-pages.yml | package → deploy; após 04/12 somente workflow_dispatch main | URL histórica https://sistemacodigolucrativo.github.io/Universal-Build/; versão seis formatos não confirmada implantada; Vercel alternativa documental |
| Testes | .github/workflows/ci.yml, smoke-android.yml, integration-android.yml; tests/ | Node, shell, Python, YAML, keytool, contratos, flavors | CI não comprova experiência autenticada/Play |

## 3. Monetização Android — evolução 21/11 a 04/12
Caminho base core/ads/src/main/java/br/com/universalbuild/core/ads/.
| Arquivo/classe | Responsabilidade real |
|---|---|
| AdMobConfig.kt / MasterApplication / app Gradle | Lê config e ativa modo/flags; app ID/resource, BuildConfig; debug off/test; prodRelease live só se configurado |
| AdMobRuntime.kt / AdConsentGate.kt | UMP, estado de autorização, inicialização única SDK, privacy form, geração de requisições, cache e guards; onHostResumed/onHostStopped |
| AdMobBanner.kt | AdView adaptativo, rodapé, descarte, recria por geração, suprime durante App Open |
| InterstitialFrequency.kt / NaturalAdRotation.kt | três pausas elegíveis, 120s entre tentativas, alterna comum/premiado quando ambos disponíveis; sem substituição de recusa |
| RewardedWalletPanel.kt | saldo/opt-in comum +1; exibe carteira também quando RI ativo; texto/contraste, nenhum bloqueio de produto |
| CoinLedger.kt / CoinWallet.kt / RewardOnce.kt | Long, sharedprefs universal_coins/balance, atomicidade, dedup por callback, trySpend futuro |
| AppOpenController.kt / AppOpenGate.kt | retorno quente 60s, 300s, separação 30s, cache 55min, sem cold start, evita retorno pós-clique |
| NativeAdPanel.kt / NativeAdCard.kt / NativeAdLease.kt | slot NativeAdView/MediaView, atribuição, AdChoices, CTA/mídia; descarte inclusive callback obsoleto; renovação 55min elegível; no fill sem placeholder |
| RewardedInterstitialController.kt | AlertDialog intro +5, Pular/Assistir, opt-in antes do SDK, cancelamento ao sair, callback validado +5 e mensagem; falha/recusa não creditam |
| FullScreenSeparation.kt / AdFrequencyStore.kt | guarda entre anúncios, mantém Rewarded voluntário consecutivo; persistência tentativas natural/App Open por elapsedRealtime com rebasing; apply assíncrono |
| res/layout/ub_native_ad.xml; values/coins.xml; values-pt-rBR/coins.xml; native.xml | layout nativo e strings localizadas |
| core/ads/src/test | AdConsentGate, AdFrequencyStore, AppOpenGate, CoinLedger, FullScreenSeparation, InterstitialFrequency, NativeAdLease, NaturalAdRotation, AdMobConfig | 

Fluxo Q: HomeDestination/HomeRoute → geração/histórico → botão Novo QR Code → callback natural no app → gate escolhe formato. Nenhuma feature depende do SDK para gerar QR. Base disponibiliza API/infraestrutura, não força transições do QR no contador. Consulte código real antes de afirmar linha/assinatura de método. Consentimento, foreground, tempo, cache e SDK condicionam exibição; sem garantia de fill. ID real vem do JSON do app; não reproduzir em novos projetos. O console não modifica o prêmio remoto. Ver 01/02/07.

## 4. Conhecimento operacional (procedimentos documentados, não executados nesta auditoria)
1. Obter código pela main via GitHub/clone autorizado ou Use this template para novo app. Não copiar private repo sem permissão. Verificar branch, SHA, árvore, permissões, workflow default.
2. Ambiente Android: JDK17, Gradle Wrapper, Android SDK 36/build-tools 36.0.0, Maven Central/Google. Android Studio local não obrigatório; Actions é execução prevista. Para outro stack confirmar SDK/JDK/Node/Flutter. U frontend estático pode ser servido por HTTP(S) local conforme dashboard/README; nunca inserir PAT em página não confiável.
3. Ajustar identidade via app-config.properties e tools/configure_app.py conforme README; não executar editor durante auditoria. Validação: ./gradlew validateAppConfig; python3 -m unittest discover -s tests -p 'test_*.py' -v.
4. CI Android: ./gradlew --no-daemon ktlintCheck detekt --continue --stacktrace; ./gradlew --no-daemon :app:assembleDevDebug :app:generateProdDebugBuildConfig :app:generateProdDebugResValues :app:assembleProdRelease :app:bundleProdRelease :feature:home:testDebugUnitTest :core:ads:testDebugUnitTest :feature:home:assembleDebugAndroidTest :app:lintDevDebug --stacktrace; python3 tests/verify_debug_admob.py. Conferir YAML atual antes de executar. Gates de config, debug, unit, release sem secrets e lint; AndroidTest compilado não executado.
5. CI U: node --test tests/android-repos.test.cjs tests/test-console-build-config.cjs tests/admob-settings.test.cjs tests/console-live.test.cjs tests/keygen.test.cjs tests/auto-secrets.test.cjs; bash tests/test-keygen-workflow.sh, tests/test-detect.sh, tests/test-build-flavors.sh; python3 tests/test-dashboard.py, tests/test-zip.py, tests/check-workflows.py (PyYAML). Usar workflow real para reproduzir versão/dependências.
6. Homologação física: Actions no Q, workflow Universal Build - Compilar Android, branch main (ou branch autorizada em desenvolvimento), build_target=release-apk, project_dir=., android_module=app, android_flavor=prod, java_version=17, upload_zip_path vazio. Acesso ao dispatch na integração atual não comprovado; usar UI autorizada se necessário. Não criar workflow temporário na main só para contornar.
7. Assinatura: quatro GitHub Secrets no repo/app: ANDROID_KEYSTORE_BASE64, ANDROID_KEYSTORE_PASSWORD, ANDROID_KEY_ALIAS, ANDROID_KEY_PASSWORD. Nomes públicos, valores jamais. Motor exporta UNIVERSAL_STORE_FILE/PASSWORD/KEY_ALIAS/KEY_PASSWORD e ANDROID_KEYSTORE_PATH/variáveis compatíveis. APK release verifica apksigner; AAB assinado verifica jarsigner/bundletool/manifest/versionCode. Não garantir certificado correto sem comparar fingerprint esperado.
8. AAB: aab-unsigned/both-unsigned para assinatura posterior (não publicar); aab/prod para assinar durante build com chave correta; both inclui APK debug, não substituir APK prodRelease. Selecionar run/artifact exatos, expiração, baixar ZIP, extrair. Para distribuição validar chave upload, package/versionCode, Play requisitos e autorização. Não gerar nova chave quando já existe.
9. Teste físico: instalar APK PROD sobre instalação compatível sem desinstalar/limpar; anotar saldo/histórico, usar dispositivo AdMob teste, verificar BL-006/007/008/009/013, guardar evidência sem segredos. A/B versões não comprovadas não devem ser chamadas release final. 
10. Deploy: somente U deploy-pages manual na main depois de autorização; verificar run/commit e URL/navegação. Play Store separado (AAB assinado, formulários/privacidade/Data safety/track etc.). Não há endpoint de healthcheck backend próprio; monitorar Actions, logs Android e consoles autorizados. Logs: abrir job da execução correta e primeiro erro; evitar reexecutar às cegas.
11. Rollback: preferir PR de correção ou git revert, sem force push; motor pode pin revisão anterior testada após decisão; Pages reimplantar somente autorizado. Ads off só nova compilação, não controle remoto instalado. Preservar JKS/senha e identidade; recuperação de upload via backup/Play App Signing. Backup Room/Coins não comprovado, não prometer restaurar dados apagados.

## 5. Estado do Git e qualidade
HEADs em 00/11; CI e merges em 07. Nenhum merge/deploy funcional executado neste handoff. Base/QR 52/52 core iguais no snapshot anterior; comparar novamente. Não misturar as PRs antigas nem Dependabot. Gates/documentos históricos têm horários em UTC; links fixos em 10.
