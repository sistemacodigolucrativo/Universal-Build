# 05 — AdMob: configuração centralizada, módulo nativo e operação segura

## Estado atual — 04/12/2026

**Snapshot vigente em 04/12/2026:** [Progresso e últimas implementações](../PROGRESSO-IMPLEMENTACOES.md). Seis formatos demonstrados no QR Studio; Rewarded +1, Intersticial Premiado +5 Coins e persistência confirmada. Base off, QR live, 46/46 core idênticos, CI 8/8 nos HEADs auditados. Banner consolidado; cinco etapas Android e três extensões do painel em PRs empilhadas, sem merge/deploy. Branch funcional `implementation/admob-rewarded-interstitial`. A etapa seguinte é auditoria de regressões/conformidade e consolidação autorizada. Os registros anteriores são históricos.

| Formato | Implementação |
|---|---|
| Banner | Rodapé adaptativo, recuperação UMP, contraste e espaçamento; main consolidada |
| Interstitial | Novo QR Code após resultado; três transições e 120s entre tentativas; cache 55min |
| Rewarded | Opt-in, 1 Coin por evento SDK, guarda contra duplicação, saldo local persistente; sem cobrança/limite de QR |
| App Open | 60s em segundo plano, retorno quente, cooldown 300s, separação 30s, cache 55min; abertura a frio sem anúncio |
| Native Advanced | Slot após conteúdo/histórico, Publicidade, AdChoices, mídia, CTA, consentimento e descarte; sem Coins |
| Rewarded Interstitial | Introdução com Pular/Assistir, +5 após callback, alternância e frequência compartilhadas com comum |

O QR Studio usa seis formatos em live na branch funcional; main só banner. Base off, sem IDs comerciais. O painel suporta três formatos na main e três extensões opcionais nas PRs #15–#17. Homologação física prodRelease assinado com dispositivo de teste. Native demonstrado por captura; introdução +5 do Intersticial Premiado registrada e o responsável confirmou crédito exato e persistência. Rewarded comum +1, mesma carteira. Ainda testar recusa e fechamento sem recompensa, frequência, ciclo de vida, consentimento e regressões. Confirmar quantidade 5/item Coin no painel AdMob (não verificada após captura de 1 5Coin). Nenhuma aprovação Play inferida.

**Histórico anterior:**

> **Estado histórico (21/11/2026):** Universal Build #5/#7 **mescladas e GitHub Pages implantado** (run [44926916377](https://github.com/sistemacodigolucrativo/Universal-Build/actions/runs/44926916377)). QR Studio MVP #6 e AdMob #7 **mescladas à main**, com gates Android aprovados na branch de integração. Kotlin Master AdMob #12: **mesclada à main** com [gate completo aprovado](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/actions/runs/44926643754) e [integração aprovada](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/actions/runs/44926643940). PR 8 no QR Studio é somente experimento de banner de teste, não publicada em main. Valores e deploys devem ser verificados novamente em cada retomada.


> **Atualização operacional em 21/11/2026:** as PRs [Universal Build #5](https://github.com/sistemacodigolucrativo/Universal-Build/pull/5) e [#7](https://github.com/sistemacodigolucrativo/Universal-Build/pull/7) foram **mescladas à `main`**. A interface de AdMob permite escolher a branch para gravar configurações e despachar builds; também oferece toasts, progresso de etapas e downloads. Conferir [manual novo](../CONSOLE-UX-ADMOB-PROGRESSO.md) e o último run do GitHub Pages antes de afirmar que está publicado. As integrações Android no Kotlin Master e QR Studio estão mescladas à `main` após os gates Android aprovados.

**Retrato histórico (pré-merges, 21/11/2026):** a seção abaixo registra como estavam as PRs antes da promoção. O estado operacional vigente está no snapshot de 04/12 no início do documento e deve ser revalidado no GitHub em cada retomada.

## O que pertence a cada repositório

| Local | Função | Evidência atual |
|---|---|---|
| Universal Build | UI, validação e persistência dos IDs e formatos por app, no GitHub do projeto selecionado | [PR 5](https://github.com/sistemacodigolucrativo/Universal-Build/pull/5), branch `feat/admob-settings-console` |
| Kotlin Master | Módulo nativo reutilizável `:core:ads` (SDK Google Mobile Ads Next-Gen, UMP, banner, APIs de intersticial e recompensado), configuração Gradle | [PR 12](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/pull/12), branch `feature/universal-admob-native` |
| QR Studio | Adaptação do módulo genérico ao app derivado | [PR 7](https://github.com/sistemacodigolucrativo/QR-Studio/pull/7), branch `feature/universal-admob-native` |
| QR Studio experimental | Banner demonstrativo habilitado em `mode=test` | [PR 8](https://github.com/sistemacodigolucrativo/QR-Studio/pull/8), branch `experiment/admob-test-banner` |

**Não fazer merge automático de PRs por estarem abertas.** A PR de experimento tem base `feature/universal-admob-native`, não `main`. O app funcional está em [PR 6](https://github.com/sistemacodigolucrativo/QR-Studio/pull/6), também não necessariamente presente na `main`.

## Contrato de configuração

O console escreve `config/universal-build-admob.json` **no repositório do app selecionado**. Exemplo seguro (sem IDs reais):

```json
{
  "version": 1,
  "mode": "off",
  "appId": "",
  "units": {"banner": "", "interstitial": "", "rewarded": ""},
  "enabled": {"banner": false, "interstitial": false, "rewarded": false},
  "interstitialCooldownSeconds": 120
}
```

Validação de formato: App ID `ca-app-pub-<16 dígitos>~<10 dígitos>`; unidades `ca-app-pub-<16 dígitos>/<10 dígitos>`. Os IDs não autenticam a conta e não são secrets, mas **não cole IDs de terceiros indiscriminadamente em documentação pública**. Não inclua tokens/segredos.

## Regras do código Android em análise

- Sem arquivo ou com `mode=off`: `ADS_MODE=off`; nenhum anúncio solicitado.
- Em `dev/staging`, se configurado para teste/produção, a lógica Gradle da PR utiliza **IDs de demonstração do Google** e modo `test`. Isso permite manter IDs reais *cadastrados* sem usá-los para impressões no APK de desenvolvimento.
- Em `prod`, somente `mode=live` + App ID e IDs reais válidos permitem solicitar anúncios. `mode=test` vira `off` em produção.
- Banner: `AdMobFooter()` foi preparado para ocupar o rodapé Compose após inicialização/consentimento, sem sobrepor o conteúdo.
- Intersticial: `showInterstitialAtNaturalBreak(activity)` tem cooldown; requer **transição natural** da experiência, não deve ser disparado ao iniciar o app, criar QR ou tocar arbitrariamente.
- Recompensado: `showRewardedAfterOptIn(activity,...)` exige consentimento e ação explícita. O callback de recompensa **não equivale a crédito seguro de moedas**. Para moedas/saldo persistente, usar backend com Server-Side Verification, idempotência e ledger antes de implementar recompensa monetária.
- Google UMP atualiza consentimento antes de inicializar/requisitar anúncios; opções de privacidade quando exigidas. Falha da solicitação de consentimento impede ads no fluxo documentado.

## Sequência correta de implantação

1. Conferir PRs e CI; revisar o contrato e a compatibilidade de versões do SDK/UMP com docs oficiais atuais.
2. Após autorização e merge das alterações genéricas, publicar o console via GitHub Pages e **confirmar a UI nova no navegador**.
3. Incorporar o módulo ao aplicativo correto (em app já derivado, não acontece automaticamente).
4. Pelo painel, configurar `mode=test`, IDs conforme aplicação, habilitar somente formatos com layout/ponto de exibição realmente implementados.
5. Recompilar **APK prodRelease assinado** para homologação física, com dispositivo de teste AdMob; devDebug somente CI/diagnóstico interno. Validar consentimento, carregamento, orientação, offline, acessibilidade e ausência de erro/crash em dispositivo.
6. Para produção, revisar conta/admissibilidade do app, Play Data Safety, política de privacidade, UMP, app-ads.txt quando aplicável, IDs e políticas Google; só então `mode=live` e AAB de release assinado.
7. Documentar evidência do run, resultado observado no aparelho e eventuais restrições. Nunca inferir receita a partir de compilação aprovada.

## Limites importantes

- O painel salva **configuração em Git**; **não altera apps já instalados em tempo real**. App ID exige rebuild e publicação de nova versão. Controle remoto exigiria backend/ferramenta própria, **não implementada**.
- No QR Studio, APIs de intersticial e recompensado não significam exibição automática: a tela de geração não contém gatilhos apropriados de tela cheia, nem sistema de moedas validado.
- O teste visual anterior relatado pelo usuário e o status de novos runs são fontes distintas. Confirmar qual APK/commit foi instalado antes de atribuir um resultado ao código atual.
- A main do Kotlin Master já inclui módulo AdMob e correção de banner; monetização permanece off por padrão. As funcionalidades adicionais da branch App Open não estão consolidadas. Não confundir CI, homologação, merge e publicação.

### Fontes

- [Manual de configuração AdMob na PR 5](https://github.com/sistemacodigolucrativo/Universal-Build/blob/feat/admob-settings-console/docs/ADMOB-CONFIGURACAO.md)
- [Manual de implementação Android na PR 12](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/blob/feature/universal-admob-native/docs/ADMOB-NATIVO.md)
- [Google Mobile Ads Next-Gen](https://developers.google.com/admob/android/next-gen/quick-start), [test ads](https://developers.google.com/admob/android/next-gen/test-ads), [privacy/UMP](https://developers.google.com/admob/android/next-gen/privacy)

### Implementação atual e próximas etapas

`CoinWallet`/`CoinLedger` mantêm saldo Long em SharedPreferences `universal_coins`, `balance`; `RewardOnce` evita duplicidade por exibição. Não é carteira segura contra dispositivo adulterado, nem sincronizada. `trySpend` reservado para uso futuro; exemplo 10 Coins por +10 QR Codes ainda sem regra/UX. A opção App Open só aparece habilitável no novo console se ambas as chaves do JSON forem declaradas. Revalidar documentação oficial de cada formato e backlog antes de implementação/distribuição; use a matriz de progresso como fonte de evidências, não os retratos históricos.

### Economia e contrato vigentes

Rewarded comum +1; Intersticial Premiado +5. CoinLedger credita atomicamente e publica após persistência; RewardOnce impede repetição por exibição. A divergência de metadados do SDK no Intersticial Premiado é registrada e o valor prometido +5 é preservado após evento válido. Não creditar por clique, recusa ou fechamento sem evento. Nenhum limite QR ou resgate ativo. Os formatos appOpen/native/rewardedInterstitial são opcionais independentes no v1, sem injetar chaves em projetos legados. Universal Build não modifica o prêmio remoto. A aprovação funcional não encerra Revisar depois.
