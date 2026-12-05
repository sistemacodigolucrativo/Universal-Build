# 08 — Protocolo de retomada e atualização incremental

> Auditoria documental em 05/12/2026. Datas de commits em UTC. U = Universal Build; K = Kotlin Master; Q = QR Studio. Referências E## e C## resolvidas em 07; REQ, ADR e BL são índices novos, não números históricos. Conteúdo ordenado por origem temporal e dependência; prioridades operacionais em 04. Não é autorização de implementação.

## Ordem obrigatória da nova IA
1. Ler 00, 01, 02, 03, 04, 05, 06, 07 e este 08; usar 10/11 para abrir documentos originais e histórico Git; ler AGENTS.md. 09 é prompt copiável, não permissão de executar ações.
2. Confirmar owner/repo, main atual, HEAD, branch de trabalho, permissões, PRs, CI e versão implantada. Se privado inacessível, declarar; não inventar. Repositórios: U orquestrador, K template nativo, Q derivado.
3. Comparar a solicitação atual com REQ/ADR/BL e código real. Verificar se já existe; evitar duplicar PRs ou funcionalidades. Classificar decisão, execução e evidência separadas.
4. Delimitar tarefa e riscos, preservar recursos e escopo, priorizar ação efetivamente autorizada. Não iniciar propostas. Em procedimentos físicos, avançar uma etapa por vez e aguardar retorno do proprietário.
5. Código: branch dedicada, PR, testes proporcionais ao risco. Não editar main/merge/deploy/Play/assinar release real/excluir branch/rotacionar chave sem autorização específica. A exceção passada para merge das três candidatas e handoff documental não vale para operações futuras.
6. Mudanças comuns core: aplicar com cuidado K/Q, verificar todos os blobs (baseline 52/52), não copiar IDs nem identidade; produto em feature/app derivado. U só config/build/assinatura. Não usar Android Master/WebView como substituto.
7. Build: inspeção de YAML e flavor; CI debug/unsigned é interno; teste físico sempre release-apk/prod assinado via motor U com chave compatível e aparelho teste AdMob. Não desinstalar/limpar dados sem autorização, não clicar em próprios ads, não repetir impressões reais. Não inventar link de artifact nem resultado. Confirmar versão e SHA.
8. Verificar erros/logs, não ignorar gates para aprovar. Resultado de CI não equivale a aparelho, merge ou deploy. Relatar pendências, alternativas e decisões próprias. Se ferramentas não suportarem dispatch, usar procedimento autorizado no UI; não contornar sem escopo.
9. Publicação separada: Pages manual na main, Play somente com autorização e AAB assinado/assinatura/package/versionCode/políticas/conta. Nunca revelar secret/PAT/JKS/Base64/senhas. Não ler valores de Secrets; verificar apenas presença quando permitido.
10. Após autorização, concluir a tarefa com commit/PR/run/artefato e testes, documentar o que não foi feito, riscos e rollback. Atualizar conhecimento conforme regras abaixo.

## Regras permanentes, origem e vigência
| Escopo | Regra | Origem | Vigência |
|---|---|---|---|
| Ecossistema | U/K/Q separados; main fonte oficial de cada | E10, C09 | Atual |
| Desenvolvimento | Ler código/impacto, preservar funções, segurança/performance, branch+PR+CI; autorização main/produção | instruções do proprietário, E10 | Atual |
| Core e produto | Base off genérica, IDs próprios no derivado, core espelhado; não misturar produto | E02/E06/C08 | Atual |
| Testes | PROD assinado físico, debug CI; SHA/variant/artefato, evidência | C01/E06 | Atual |
| Ads | Consentimento, dispositivo teste, opt-in, sem tráfego artificial; +1/+5; não mudar economia sem decisão | C02/C05/C06/E09 | Atual |
| Carteira | Mesmo saldo, persistência, não cobrar funções atuais; não garantir recuperação desinstalação | E06 | Atual |
| UI | Não redesign fora escopo; contraste/insets específicos autorizados | C08, E06 | Atual com escopo específico |
| Git | 13 PRs empilhadas aguardando merge | E06 histórico | Substituída C09; já integradas |
| Deploy | push automático Pages | E01/E04 histórico | Substituída ADR-016 |
| Chaves | Backup, não regenerar, zero exposição de secrets | E05/E12 | Atual |
| Auditoria documental | preservar histórico; salvar Markdown organizado; sem código | C10 | Tarefa atual, não autorização ampla |

## Mecanismo de atualização
- Nova solicitação: próximo REQ sequencial, origem, data, descrição/local, aceites, decisão, execução, evidência, dependências e observações. Não renumerar IDs antigos.
- Nova decisão: novo ADR, contexto/alternativas/justificativa/consequência; marcar anterior SUBSTITUÍDA e linkar novo. Sem decisão implícita.
- Trabalho pendente: novo BL único ou atualizar BL existente; classe/prioridade e aceites; evitar duplicação entre 02/04/06/07. Mudança de prioridade explicada.
- Nova implementação: alterar status somente com commit, branch, diff e run; teste físico tem fonte, dispositivo/versão, saldo antes/depois e resultado; publicação tem URL/run/versão. Teste/merge/publicação são estados separados.
- Linha cronológica em 06 e 11 (data UTC, evidência); atualizar 00/01/05 quando estado atual mudar; 07 registra novas contradições e lacunas. Atualizar inventário 10 e revisão 12 quando documentos mudarem. Prompt 09 sempre aponta próximo marco.
- Cada relatório deve registrar owner, repo, branch, HEAD antes/depois, arquivos, PR, runs, resultados, testes não feitos, risco, próxima ação, rollback. Sem histórico reescrito. Preferir links permanentes em vez de duplicar conteúdo; manter snapshots originais.
- Publicar pacote somente em docs e entradas de navegação autorizadas; uma fonte central U, apontadores K/Q. Novos handoffs reutilizam índices, revisam estado e anexos realmente acessíveis, não reconstroem tudo do zero.
- Revisar se novos commits documentais acionaram CI; não afirmar success até consulta. Sem declarar cobertura integral de fontes indisponíveis.

## Ponto de retomada do snapshot
M14/05-12: main consolidada, CI pós-merge aprovado. Próximo gate: homologação física da main do QR Studio (BL-006–009/013 e APK BL-012) e validação remota/assinatura/publicação separadas. Não repetir a consolidação.
