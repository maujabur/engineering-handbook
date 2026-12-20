# Ferramentas

## esp-recover — recuperação de ESP32-S3 preso em modo download
**Busca:** ESP32, ROM, boot, reset, watchdog, USB Serial/JTAG, esptool, gravação.

**Problema:** após entrada manual em download, o reset convencional pode deixar o chip na ROM. O reset explícito por watchdog recuperou a aplicação na bancada.

**Aplicabilidade:** Linux, ESP32-S3 com USB Serial/JTAG nativo, esptool 4.14.x ou 5.x. Porta selecionada explicitamente. Consulte o manual antes de executar.

**Estado em 2026-12-16:** integrado à `main` do linux-toolbox e validado em bancada pelo PATH com esptool 4.14.0. Após entrada em download por software, a ferramenta executou o reset por watchdog e confirmou a reenumeração USB. Uma leitura 9P independente confirmou o retorno da aplicação. Compatibilidade com 5.x avaliada apenas em simulação.

**Limitações:** o sucesso da ferramenta não comprova o boot da aplicação. A verificação da porta não garante exclusividade. Outros chips, USB-OTG, adaptadores UART e Secure Download estão fora do escopo. Confira a instalação local.

**Referências:** [manual vigente](https://github.com/maujabur/linux-toolbox/blob/main/docs/esp-recover.md) e [implementação integrada](https://github.com/maujabur/linux-toolbox/blob/8d8099e428869f6082ee04d0bf4730cf14078d39/scripts/esp-recover.sh).

**Evidências:** [validação da ferramenta instalada](https://github.com/maujabur/embedded-9p/blob/2a540a9573d4175cb1daed2469b28939d1317797/coordination/reports/20261216-0511_codex_infra006-esp-recover.md) e [ensaios do comando esptool após entrada manual e por software](https://github.com/maujabur/embedded-9p/blob/95f7c95fb387914b7860115add7082e76e9a03a1/coordination/reports/20261216-0422_codex_m003j-watchdog.md).

## awesome-gamedev-agent-skills — referência para agentes de desenvolvimento de jogos
**Busca:** game development, Agent Skills, Codex, Kiro, Three.js, playtest, Playwright, game feel, câmera, física, IA, steering, simulação, geração procedural, gamepad, IMU.

**Finalidade:** catálogo externo de instruções, exemplos e scripts para agentes de desenvolvimento de jogos; não é uma engine nem uma dependência de execução dos jogos. Aplicável especialmente à série Rider e a outras experiências interativas.

**Aplicabilidade:** consultar seletivamente `web-game-playtest` (interação real no navegador, screenshots e erros), `game-ai`, `ai-behavior-trees-utility-ai`, `physics-tuning`, `procedural-gen`, `camera-systems`, `input-systems`, `game-feel`, `game-visuals` e `game-loop`. Prioridade experimental: complementar os testes de lógica e simulação do Street Rider com testes de interação via navegador. Preservar a arquitetura, os testes, o funcionamento offline e os requisitos de cada projeto.

**Estado em 2026-12-20:** recurso externo Apache-2.0 avaliado documentalmente; instalação, compatibilidade operacional e benefícios ainda não homologados por nós. Prevista preservação por fork sob controle do responsável e clone local, com revisão das alterações upstream antes de atualizar as skills utilizadas.

**Limitações:** o catálogo cobre várias engines; exemplos de disciplinas nem sempre têm implementação direta em Three.js. Na avaliação, as skills de Three.js referenciavam r187, enquanto Street Rider utilizava r164: verificar a API local, sem migração automática. Não instalar todas as skills nem habilitar o roteador global indiscriminadamente; revisar instruções e scripts antes de executar, delimitar escopo e orçamento de ciclos autônomos. Testes de bots e de navegador não substituem playtest humano nem medição no hardware-alvo.

**Referências:** [upstream](https://github.com/gamedev-skills/awesome-gamedev-agent-skills), [catálogo](https://github.com/gamedev-skills/awesome-gamedev-agent-skills#catalog), [compatibilidade](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/docs/COMPATIBILITY.md) e [web-game-playtest](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/main/skills/web-engines/web-game-playtest).

**Evidência documental:** [snapshot upstream de 20/12/2026](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/4a1a306d4edd3b7668012d3f5a2849246ed5be10); [testes existentes do Street Rider](https://github.com/maujabur/street-rider/blob/main/project/TESTING.md). Não há evidência de execução das skills em nossos projetos nesta data.

## kiro-move — mover projetos preservando conversas do Kiro
**Busca:** Kiro IDE, migração de workspace, sessões, histórico de agentes, caminhos, Git worktree, reorganização de repositórios.

**Problema:** mover um projeto com `mv` pode deixar conversas de agentes associadas ao caminho anterior do workspace. O utilitário Python `kiro-move` move a árvore e migra sessões correspondentes (inclusive de subpastas), atualizando seus caminhos e índices. Oferece dry-run, registro de operações e undo do último movimento registrado; tenta reparar vínculos de Git worktrees e avisa sobre referências textuais ao caminho antigo.

**Aplicabilidade:** Linux, armazenamento local de sessões do Kiro compatível com a estrutura tratada pelo script. Fechar janelas e processos pertinentes, efetuar backup dos dados de sessão, simular com `kiro-move -n ORIGEM DESTINO`, conferir o destino e executar sem `--force`. Verificar projeto, sessões, avisos e log após cada movimento.

**Estado em 2026-12-20:** script local existente, inspecionado documentalmente e utilizado com sucesso conforme relato do responsável na reorganização do projeto Escalada e da árvore openFrameworks. Identificou referência residual em script auxiliar. Repositório próprio criado e distribuição pelo PATH relatada pelo responsável. Baseline preservada, com documentação e nove testes sintéticos de CLI executados com sucesso (Python 3.12/Linux), sem alterar o script.

**Limitações:** não é uma transação atômica; falhas parciais podem deixar a pasta movida e sessões pendentes. Undo coberto inicialmente por teste sintético; recuperação de falhas parciais e reparos de worktrees exigem homologação específica. Não reescreve referências nos arquivos do projeto. A estrutura interna do Kiro pode mudar; não presumir compatibilidade com outras versões ou plataformas. Não publicar dados de sessões, logs privados ou credenciais.

**Referência e evidência:** implementação local fornecida pelo responsável e relato de migração bem-sucedida em 20/12/2026. [Repositório canônico (acesso restrito)](https://github.com/maujabur/kiro-move), [baseline com testes e documentação](https://github.com/maujabur/kiro-move/tree/fb00db19abcf26b0a3329520292fdd75198795cf). Recuperação transacional e compatibilidade continuam prioridades de evolução.
