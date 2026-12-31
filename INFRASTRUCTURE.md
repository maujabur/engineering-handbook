# Infraestrutura

## Ferramentas de operação Linux e sessões remotas
**Busca:** tmux, SSH, agentes, sessões persistentes, supervisão, recuperação de sessão.

**Origem:** [linux-toolbox](https://github.com/maujabur/linux-toolbox). Consulte os utilitários e documentação existentes antes de criar novos scripts de operação. A restauração da estrutura de uma sessão não garante a restauração dos processos ou do trabalho.

## Permissões do codex-agente no Linux
**Busca:** Codex CLI, workspace-write, rede, on-request, approvals_reviewer, Git, SSH.

**Aplicabilidade:** [procedimento no linux-toolbox](https://github.com/maujabur/linux-toolbox/blob/main/docs/codex-agente.md) para projetos confiáveis com diretório próprio do codex-agente. Habilita rede no sandbox e encaminha pedidos de ampliação de permissões ao usuário. Políticas gerenciadas e opções da sessão podem prevalecer.

**Evidência em 2026-12-16:** [configuração e testes](https://github.com/maujabur/linux-toolbox/commit/b7f86657cabd53af754a0effe55637a4400ef59e). Quatro valores confirmados por config/read em processo isolado do Codex CLI 0.177.4.

## Ambientes ESP-IDF isolados
**Busca:** ESP-IDF, versões, esptool, Python, toolchain, build reproduzível.

**Prática:** manter versões de SDK e dependências isoladas; conferir ambiente ativo e ferramentas disponíveis antes de instalar ou compilar. Há experiência de bancada com ESP-IDF 5.5.6 e versões 6.x. Não presumir que um ambiente esteja instalado em determinada máquina. Consultar documentação do projeto e estado local.

## Contêineres Docker em servidores compartilhados com agentes
**Busca:** Docker, Compose, grupo docker, tmux, sg docker, sub-rede, portas, Tailscale, firewall.

**Prática:** projeto Compose próprio com sub-rede explícita fora de 172.17.0.0/16, portas publicadas só em loopback e na interface Tailscale, `restart: "no"` em experimentos e verificação de portas e sub-redes antes de subir. Quem entra no grupo `docker` só o obtém em sessões novas: um servidor tmux iniciado antes não o herda. Compare `id -Gn` do processo com `id -Gn <usuário>` e use `sg docker -c '...'` sem reiniciar sessões. O acesso ao grupo `docker` equivale a root; não o use para contornar permissões negadas. Firewall do host pode não ser inspecionável sem sudo; registre a limitação e teste as portas de fora do contêiner.

**Evidência em 2026-12-16:** laboratório Frigate (relatório local).

## Ensaios de desempenho em aparelho Android físico, conduzidos por um servidor (ADB e DevTools)
**Busca:** Android, tablet, SM-T225, ADB, adb reverse, adb forward, DevTools, Chrome, Playwright, connectOverCDP, desempenho, FPS, perfil de CPU, temperatura, bateria, ensaio físico, aplicação web, simulação.

**Prática:** o servidor serve a página (`adb reverse`), abre-a no Chrome do aparelho com depuração USB autorizada (`adb forward` do soquete `chrome_devtools_remote`, `connectOverCDP`) e lê do Android temperatura, estado térmico, bateria e frequências **entre** as medições, sem mudar configurações do aparelho. Serve para comparar revisões e tratamentos; não substitui o teste humano de sensação. O método de comparação pareada está em [Procedimentos](PROCEDURES.md#comparar-duas-revisões-de-uma-simulação-em-node-e-num-dispositivo-android-com-verificação-de-equivalência).

**Armadilhas observadas (Deep Rider e Flock Lab):**
- Abas antigas deixadas por ensaios interrompidos dividem memória e CPU e chegaram a inverter resultados: recuse começar com outras abas abertas e feche as suas ao terminar.
- O Chrome pode ir a segundo plano e derrubar o soquete DevTools no meio da bateria: grave o resultado parcial a cada medição e restabeleça o `forward`. Conecte o Playwright com a página ociosa; uma página que bloqueia a thread principal faz o `attach` esgotar o tempo, e o isolamento de origem (COOP/COEP) impediu o `attach` no Chrome 159.
- Conte quadros pelo carimbo de tempo do quadro, não por chamadas de `requestAnimationFrame`.
- Meça de fora quando o tratamento for o próprio instrumento; a instrumentação fina custou de 4% a 45% conforme a carga.
- Alterne a ordem dos tratamentos entre rodadas e leia o estado térmico entre medições.
- A porta USB decide se a bateria cai durante o ensaio (500 mA não acompanhou; outra carregou cerca de 880 mA líquidos): registre-a.
- O PowerVR GE8320 não tem `EXT_disjoint_timer_query_webgl2`: o tempo de GPU não é medível.
- O aparelho é um recurso compartilhado: confirme com o responsável que ele está liberado antes de usá-lo e registre quem o reservou.

**Estado em 2026-12-31:** observado num Samsung SM-T225 (Android 14, Chrome 159) ligado por USB a um servidor Linux, nas Missões 018-A a 019 do Deep Rider e 015 do Flock Lab. Um só modelo de aparelho.

**Referências (cada projeto mantém as suas):** Deep Rider: [PROFILING.md](https://github.com/maujabur/deep-rider/blob/main/project/PROFILING.md), `tools/tablet-ab.cjs`, `tools/tablet-dive.cjs`, `tools/cpu-profile.cjs`, `tools/device-probe.mjs`. Flock Lab: [qa/custo-tablet.cjs](https://github.com/maujabur/flock-lab/blob/main/qa/custo-tablet.cjs) (recusa tela apagada e outras abas e desfaz o que fez), [MEDICOES.md](https://github.com/maujabur/flock-lab/blob/main/MEDICOES.md#missão-015).

**Limitações:** DevTools conectado durante as medições. Sem biblioteca comum: com dois consumidores de necessidades distintas seria prematura. Este registro não autoriza o uso do aparelho nem diz onde ele está.

Este catálogo não contém credenciais, endereços privados, inventário de hosts ou autorização de acesso.
