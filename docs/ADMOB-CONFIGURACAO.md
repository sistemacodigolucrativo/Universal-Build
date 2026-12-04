# Configurações de AdMob por projeto no Universal Build

**Estado vigente (04/12/2026):** [mapa de progresso e homologações](PROGRESSO-IMPLEMENTACOES.md). Seis formatos demonstrados no QR Studio; contrato completo na branch `implementation/admob-rewarded-interstitial`. Extensões opcionais App Open/Native/Rewarded Interstitial nas PRs #15–#17, sem merge/deploy. Coins +1/+5 são responsabilidade Android; configuração remota 5/Coin e 1/Coin deve ser confirmada.

## Onde editar

No console Universal Build, conecte o GitHub, selecione um repositório Android e abra **2 · Monetização · Google AdMob**. O formulário lê e grava `config/universal-build-admob.json` **no repositório Android e na branch selecionados**. A gravação cria um commit nessa branch, com confirmação explícita do operador. A instalação dos workflows, diferentemente, atua na branch padrão e requer confirmação.

O console é uma aplicação web estática: **não possui backend de monetização, nem instala SDK Android por alterar esse JSON**. O módulo nativo `:core:ads` e a configuração Gradle foram implementados em projetos Android: as PRs 7 do QR Studio e 12 do Kotlin Master foram mescladas à `main` em 21/11/2026, após os respectivos gates de CI. Não se deve presumir que todos os aplicativos derivados receberam essas alterações automaticamente. **Sem integração Android no app/branch compilada, salvar JSON é apenas configuração persistida e versionada.**

## Formato do arquivo

```json
{
  "version": 1,
  "mode": "off",
  "appId": "",
  "units": {
    "banner": "",
    "interstitial": "",
    "rewarded": "",
    "appOpen": "",
    "native": "",
    "rewardedInterstitial": ""
  },
  "enabled": {
    "banner": false,
    "interstitial": false,
    "rewarded": false,
    "appOpen": false,
    "native": false,
    "rewardedInterstitial": false
  },
  "interstitialCooldownSeconds": 120
}
```

O exemplo mostra uma Base atualizada com os seis formatos declarados, todos desativados. App Open, Native e Rewarded Interstitial são opcionais e independentes no v1: em branches antigas sem as duas chaves correspondentes, não injetar o formato; manter controles desativados. QR Studio live tem seis flags true e unidades próprias.

- **off**: padrão seguro, não devem ocorrer solicitações de anúncios.
- **test**: integração Android deve utilizar apenas o App ID de teste do Google (`ca-app-pub-3940256099942544~3347511713`) e as unidades oficiais de teste; IDs próprios cadastrados permanecem persistidos, mas não devem ser empregados em requisições de anúncios nesse modo.
- **live**: exige um App ID válido, diferente do ID de demonstração, pelo menos um formato habilitado e unidade real para cada formato ativo. O painel bloqueia IDs demonstrativos nos formatos habilitados.

Os códigos de aplicação e de unidade de anúncio são identificadores públicos do AdMob, não segredos de autenticação. Não coloque tokens, senhas de conta, chaves de assinatura nem credenciais no arquivo.

## Contrato de integração Android e verificação por branch

1. O projeto Android deve interpretar e validar `config/universal-build-admob.json` **antes de compilar**; no código das PRs 12/7, `dev/staging` usam IDs demonstrativos, enquanto `prod` em `mode=test` permanece desligado. A verificação do console não substitui essa proteção do Gradle.
2. Para GMA Next-Gen SDK, o App ID precisa ser informado na inicialização; o Google UMP também exige App ID no `AndroidManifest.xml`. Modificar o App ID não atualiza automaticamente um APK já instalado.
3. Instanciar os formatos apenas quando houver SDK, consentimento e pontos de exibição explícitos. Evitar intersticiais em interações inesperadas. Aplicar o intervalo mínimo configurado.
4. Para vídeos recompensados, conceder moedas somente após o callback de recompensa validado; em sistema com saldo persistente, aplicar controles antifraude, idempotência e ledger no backend. **Este painel não concede recompensas**.
5. Atualizações das unidades de anúncios num app **já instalado** somente serão possíveis sem nova versão se houver um backend de configuração remota implementado e compatível; este painel salva exclusivamente no GitHub.

O modo `off` deve continuar funcional sem solicitar anúncios; o módulo Kotlin atual inclui dependências SDK mesmo desativado. Para apps com SDK efetivamente habilitado, atualizar consentimento de usuário, política de privacidade, Play Data Safety e políticas de anúncios antes da publicação.

## Verificação

CI executa `node --test tests/admob-settings.test.cjs` (modo seguro, validação dos IDs, IDs de teste, controle de cooldown e presença dos campos do console). O fluxo completo no Android, aprovação de consentimento UMP e veiculação de anúncios **não são cobertos pelos testes desta etapa**.

Referências: [GMA Next-Gen](https://developers.google.com/admob/android/next-gen/quick-start), [anúncios de teste](https://developers.google.com/admob/android/next-gen/test-ads), [UMP](https://developers.google.com/admob/android/next-gen/privacy).


## Implementações e operação da interface

- [Painel — PR 5](https://github.com/sistemacodigolucrativo/Universal-Build/pull/5); [módulo Kotlin — PR 12](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/pull/12); [QR Studio — PR 7](https://github.com/sistemacodigolucrativo/QR-Studio/pull/7).
- [Novo console e sequência de uso](CONSOLE-UX-ADMOB-PROGRESSO.md). A seleção de branch no painel permite testar a PR do aplicativo sem gravar o JSON em sua `main`.
- Alterar IDs não atualiza aplicativos instalados; recompilar na branch que recebeu o JSON. Não publicar com dados de teste como se fossem anúncios monetizados.

## App Open (extensão opcional do contrato v1)

As branches que implementam App Open declaram `units.appOpen` (string) e `enabled.appOpen` (boolean). O painel habilita os controles apenas quando a branch declara ambas as chaves no JSON; não injeta o formato em projetos legados. A ausência das chaves preserva o contrato antigo. Em modo live é exigido ID real; em test usa-se o ID oficial `ca-app-pub-3940256099942544/9257395921`. O painel não exibe anúncios nem concede Coins. A implementação Android decide os momentos permitidos, o intervalo, consentimento e ausência de conflito com outros formatos. O App Open não é permitido no programa Families. Referências: https://developers.google.com/admob/android/next-gen/app-open/single-load e https://support.google.com/admob/answer/9341964 .

## Verificação operacional histórica — App Open

Universal Build CI [47302318142](https://github.com/sistemacodigolucrativo/Universal-Build/actions/runs/47302318142) e [47302488184](https://github.com/sistemacodigolucrativo/Universal-Build/actions/runs/47302488184) aprovados na fonte App Open `bc223414ec28a2c9c8da7f7c1f18412edd688e63`. Cobertura adicional: ausência de chaves App Open preserva schema legado; extensão valida IDs e flags; modo test usa demo; modo live rejeita demo. Não equivale a teste autenticado do painel hospedado. Homologação física usa `release-apk`/`prod` assinado com dispositivo de teste; nenhum formato é ativado em APK existente por editar apenas o JSON.

## Native avançado — extensão opcional v1 (04/12/2026)

A branch `implementation/admob-native` adiciona `units.native` e `enabled.native` independentemente de App Open. Sem as duas chaves declaradas, o controle não fica ativo; projetos anteriores preservam o schema. O modo test usa a unidade oficial `ca-app-pub-3940256099942544/2247696110`; live exige unidade real. A renderização de NativeAdView/MediaView, atribuição, AdChoices, consentimento, disposição de recursos e pontos de exibição pertencem ao app. Não concede Coins. CI aprovado nos HEADs auditados e exibição Native demonstrada por captura; sem merge/deploy. Referência: https://developers.google.com/admob/android/next-gen/native/advanced .

## Intersticial premiado (Beta) — 04/12/2026

Extensão opcional v1 `units.rewardedInterstitial` e `enabled.rewardedInterstitial`, sem alterar projetos que não a declaram. ID de teste 5354046379. Em live exige unidade comercial válida, distinta de IDs demonstrativos. O módulo Android apresenta introdução com recusa e recompensa, alterna com o intersticial comum e usa a mesma carteira de Coins. O console não concede moedas nem altera automaticamente APK instalado. CI aprovado nos HEADs auditados e introdução +5 capturada; crédito e persistência confirmados pelo responsável. Testes complementares pendentes; sem merge/deploy. Referências: https://developers.google.com/admob/android/next-gen/rewarded-interstitial/single-load e https://support.google.com/admob/answer/7313578 .

### Recompensas diferenciadas — 04/12/2026

Rewarded comum: 1 Coin; Intersticial Premiado: 5 Coins. A quantidade é regra do código Android; o console não concede moedas nem modifica o prêmio remoto no AdMob. Configurar quantidade 5 / item Coin no bloco Intersticial Premiado e 1 / Coin no Rewarded comum. Divergências do SDK no premiado intersticial são registradas, com crédito do valor prometido após evento de recompensa. A carteira é compartilhada. Ver PROGRESSO-IMPLEMENTACOES.md.

## Verificação operacional vigente

CI Universal Build [47320387804](https://github.com/sistemacodigolucrativo/Universal-Build/actions/runs/47320387804) e [47320397318](https://github.com/sistemacodigolucrativo/Universal-Build/actions/runs/47320397318) aprovados antes da atualização documental; ecossistema 8/8. Não substitui teste autenticado do painel publicado. APK PROD [47320241445](https://github.com/sistemacodigolucrativo/QR-Studio/actions/runs/47320241445), artifact 15833306373, aprovado. Não foi confirmado o prêmio remoto corrigido após captura 1 5Coin. Recusa/fechamento sem recompensa, frequência, regressões, UMP, políticas e consolidação seguem pendentes. Ver [mapa vigente](PROGRESSO-IMPLEMENTACOES.md).
