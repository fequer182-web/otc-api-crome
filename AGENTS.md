# Agente — otc-api

Antes de qualquer trabalho: `.cursor/skills/otc-api-strategy/SKILL.md`.

Plano: `PLAN.md` (etapa 1 P0–P5 **fechada**; daqui pra frente features). Contrato da pipe: `docs/API.md`. Layout/ABI e runbook obrigatório para exe novo: `configs/calibrations/README.md`.

Código novo neste repo. Não copiar `new-poc`.

QUALQUER MUDANÇA QUE FOR FEITA NO CODIGO NAO PODE QUEBRAR OQUE JA EXISTE E FUNCIONA EM OUTROS SERVIDORES. Cliente novo = `{buildId}.json` novo; sem `if (server)` no C++. Revalidar KarmaOT_GL ao vivo depois de mudar scan/read/act.

Novo exe: P1 completo com hints exatos e `chainSteps>0` → refine → P2 → P3 → P4 seguro → P5 → restart sem hints → Monitor. Um cliente por vez na pipe; jogo/injector/Node/Monitor no mesmo nível de privilégio. Não aceitar `chainSteps=0`, `HP copy ignored`, `already loaded` com DLL velha, nem perfil renomeado de outro PE.

DeusOT atual: `pe-a6b7516c-6a8eddb3-01ba3000-0121a200-014c.json` está verde para leitura P1/P2/P3/P5. Ponteiros Item/Creature/Tile são raw de 4 bytes nessa build. `attack`/`follow` raw com alvo não nulo não estão verdes e devem falhar fechados; não preencher RVAs manualmente. O perfil `pe-a9376da6-…` é outro PE, só P1 histórico.

Build interno: `build/` (Win32) ou `build-x64/` (x64). Artefatos finais sempre em `dist/`, com sufixo `-Win32` ou `-x64`; injector, DLL e processo com a mesma arquitetura. Sem `ReleaseNew*`.

Autorização permanente do usuário (07/09/2026): quando o jogo carregar a `OTCApi.dll` do destino de build e impedir sua substituição, encerrar esse processo sem pedir nova confirmação. Antes de encerrar, confirmar o PID atual e o caminho absoluto da DLL carregada; agir somente sobre esse PID, nunca por nome ou sobre processos não relacionados. Rebuildar no mesmo destino e avisar que o cliente precisa ser reaberto e reinjetado.

Perfis aprovados em `configs/calibrations/` são incorporados à DLL no build. A DLL usa primeiro um JSON externo válido em `<DLL>/calibrations/{buildId}.json`, útil durante a calibração, e cai para o perfil embutido se o arquivo faltar ou for inválido; nunca lê a pasta do jogo. Após P1–P5, execute `tools/embed-calibration.ps1 -BuildId <id> -Architecture <Win32|x64>`. A distribuição final pode conter somente a DLL. Backups não entram no Git.
Após o reset local de 02/09, o catálogo fonte está sem JSON; suporte histórico não
significa perfil distribuído. Ver `docs/CALIBRATION-NOTES-2026-09-02.md`.

Valantis `pe-61beeb3a-…`: recuperação P1 e restart direto comprovados. A referência
LocalPlayer apareceu em Game+4 (dado no perfil, não constante por servidor).
Cadeia com muitos passos não prova estabilidade. P2/P3/P5 voltaram a calibrar;
restart completo e regressão Karma continuam pendentes.
