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

**Aplicabilidade:** consultar seletivamente `web-game-playtest` (interação real no navegador, screenshots e erros), `game-ai`, `ai-behavior-trees-utility-ai`, `physics-tuning`, `procedural-gen`, `camera-systems`, `input-systems`, `game-feel`, `game-visuals` e `game-loop`. Uso recomendado, já avaliado no Street Rider: complementar testes de lógica e simulação com percursos de entrada real pelo navegador, incluindo recordes persistidos, resoluções pequenas e interrupções de toque. Preservar a arquitetura, os testes, o funcionamento offline e os requisitos de cada projeto.

**Estado em 2026-12-20:** recurso externo Apache-2.0 consultado diretamente de clone local. Em ensaio relatado pelo agente no Street Rider, `web-game-playtest` teve contribuição alta e `game-feel` moderada (~20 min); a primeira foi recomendada para validação complementar. As demais skills continuam sem homologação própria. Revisar alterações upstream antes de atualizar as skills utilizadas.

**Limitações:** o catálogo cobre várias engines; exemplos de disciplinas nem sempre têm implementação direta em Three.js. Na avaliação, as skills de Three.js referenciavam r187, enquanto Street Rider utilizava r164: verificar a API local, sem migração automática. Não instalar todas as skills nem habilitar o roteador global indiscriminadamente; revisar instruções e scripts antes de executar, delimitar escopo e orçamento de ciclos autônomos. Testes de bots e de navegador não substituem playtest humano nem medição no hardware-alvo. No ensaio, o runner original completou 17 passos; condução adaptativa, sensores e cancelamento de toque exigiram scripts complementares, e um botão animado causou falso negativo de estabilidade.

**Referências:** [upstream](https://github.com/gamedev-skills/awesome-gamedev-agent-skills), [catálogo](https://github.com/gamedev-skills/awesome-gamedev-agent-skills#catalog), [compatibilidade](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/docs/COMPATIBILITY.md) e [web-game-playtest](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/main/skills/web-engines/web-game-playtest).

**Evidência documental:** [snapshot upstream de 20/12/2026](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/4a1a306d4edd3b7668012d3f5a2849246ed5be10); [testes existentes do Street Rider](https://github.com/maujabur/street-rider/blob/main/project/TESTING.md). **Evidência operacional (relato do agente, 20/12/2026):** Street Rider na [revisão testada](https://github.com/maujabur/street-rider/commit/af14793764e48c38089216ba0fe00c04b6de8723), Chromium 156 headless com Playwright e renderização por software, uma seed, entrada emulada (teclado/mouse/toque/sensores). Os 313 testes existentes passaram; o playtest encontrou sobreposições de HUD em 568 × 320, buzina retida após `touchcancel` e problemas de orientação ao jogador. Relatório e 111 screenshots/logs/scripts foram relatados como armazenados temporariamente; evidência não inspecionada independentemente. Sem testes em gamepad, iOS ou dispositivo físico; sem mudanças no jogo. Preservar planos e evidências selecionadas no projeto antes de descartar os temporários.

## kiro-move — mover projetos preservando conversas do Kiro
**Busca:** Kiro IDE, migração de workspace, sessões, histórico de agentes, caminhos, Git worktree, reorganização de repositórios.

**Problema:** mover um projeto com `mv` pode deixar conversas de agentes associadas ao caminho anterior do workspace. O utilitário Python `kiro-move` move a árvore e migra sessões correspondentes (inclusive de subpastas), atualizando seus caminhos e índices. Oferece dry-run, registro de operações e undo do último movimento registrado; tenta reparar vínculos de Git worktrees e avisa sobre referências textuais ao caminho antigo.

**Aplicabilidade:** Linux, armazenamento local de sessões do Kiro compatível com a estrutura tratada pelo script. Fechar janelas e processos pertinentes, efetuar backup dos dados de sessão, simular com `kiro-move -n ORIGEM DESTINO`, conferir o destino e executar sem `--force`. Verificar projeto, sessões, avisos e log após cada movimento.

**Estado em 2026-12-20:** script local existente, inspecionado documentalmente e utilizado com sucesso conforme relato do responsável na reorganização do projeto Escalada e da árvore openFrameworks. Identificou referência residual em script auxiliar. Repositório próprio criado e distribuição pelo PATH relatada pelo responsável. Baseline preservada, com documentação e nove testes sintéticos de CLI executados com sucesso (Python 3.12/Linux), sem alterar o script.

**Limitações:** não é uma transação atômica; falhas parciais podem deixar a pasta movida e sessões pendentes. Undo coberto inicialmente por teste sintético; recuperação de falhas parciais e reparos de worktrees exigem homologação específica. Não reescreve referências nos arquivos do projeto. A estrutura interna do Kiro pode mudar; não presumir compatibilidade com outras versões ou plataformas. Não publicar dados de sessões, logs privados ou credenciais.

**Referência e evidência:** implementação local fornecida pelo responsável e relato de migração bem-sucedida em 20/12/2026. [Repositório canônico (acesso restrito)](https://github.com/maujabur/kiro-move), [baseline com testes e documentação](https://github.com/maujabur/kiro-move/tree/fb00db19abcf26b0a3329520292fdd75198795cf). Recuperação transacional e compatibilidade continuam prioridades de evolução.

## kiro-key — seleção de contas autorizadas do Kiro CLI por saldo
**Busca:** Kiro CLI, API key, créditos, usage, seleção de conta, Linux, Python, credenciais.

**Finalidade:** consultar créditos incluídos de contas autorizadas e iniciar o Kiro com a chave da conta com maior saldo. Aceita arquivo privado com chaves nomeadas ou anônimas, listagem, seleção manual e dry-run.

**Aplicabilidade:** Linux, Python 3 e Kiro CLI com `chat --v2 --no-interactive "/usage"`. Instalar pelo PATH conforme o README; manter as chaves fora do repositório, com permissão 600. A chave é passada apenas ao ambiente do processo filho.

**Estado em 2026-12-29:** v0.1.0 publicada no repositório próprio. Consulta real e seleção dry-run validadas pelo responsável no Book4; 10 testes sintéticos de CLI passaram, incluindo lançamento simulado com argumentos e diretório preservados. Lançamento com a CLI real ainda não confirmado.

**Limitações:** a autenticação por login pode prevalecer sobre a chave; verificar a identidade efetiva. O saldo não inclui add-ons. Falhas parciais limitam a seleção às consultas bem-sucedidas. A saída e a disponibilidade do modo V2 podem mudar. Usar apenas contas autorizadas; não publicar chaves ou saldos privados.

**Referências:** [repositório público e manual](https://github.com/maujabur/kiro-key), [baseline v0.1.0](https://github.com/maujabur/kiro-key/tree/f144f8403cb1f334962932b24348e6982a63ca06).

## Snapshot técnico de observação — jogos e simulações interativas

**Busca:** playtest, observabilidade, telemetria sob demanda, snapshot JSON, seed, estado da simulação, diagnóstico, comportamentos emergentes, reprodução de ocorrências.

**Finalidade:** associar uma observação humana durante a execução ao estado interno do sistema naquele instante. Um comando técnico explícito exporta um registro estruturado local, complementando capturas de tela e relatos de playtest, sem interromper ou modificar a dinâmica observada.

**Aplicabilidade:** jogos, simulações de agentes, instalações interativas e outras aplicações com estado dinâmico. Envelope candidato: versão do formato e da aplicação, instante UTC e tempo simulado, seed quando aplicável, configuração efetiva, posição e estado do objeto controlado, entidades relevantes com identificadores e estados disponíveis. O conteúdo específico pertence a cada aplicação; distinguir grandezas percebidas pelo participante de dados internos de diagnóstico. Limitar volume, explicitar campos indisponíveis e evitar dados pessoais, credenciais ou transmissão automática.

**Estado em 2026-12-24:** primeira implementação publicada no Deep Rider ([commit 4ecb6a8](https://github.com/maujabur/deep-rider/commit/4ecb6a8)). A tecla P durante o mergulho exporta JSON versão 1 com nome UTC, configuração, estado do veículo, fauna até 50 m e dados de instrumentos/diretor separados. Segundo o relatório do agente, 45/45 testes focados e 11/11 verificações em Chrome headless com SwiftShader passaram, incluindo capturas sucessivas, propulsão mantida, dois layouts de teclado, offline e execução em subdiretório; maior JSON observado: 13,9 KB. Validação humana em dispositivo físico ainda pendente. É candidata à reutilização na série Rider e em outros projetos, não uma biblioteca comum disponível.

**Limitações:** snapshot pontual não é histórico contínuo, gravação integral, savegame nem garantia de reprodução determinística. Não acrescentar controles permanentes ao HUD por padrão. Preservar operação offline; validar ausência de efeitos sobre a simulação e adequação de custo e tamanho.

**Referências:** [especificação inicial no Deep Rider](https://github.com/maujabur/deep-rider/blob/main/project/ROADMAP.md#technical-observation-snapshot-and-mobile-stop-simplification-2026-12-24) e [visão transversal da série Rider](https://github.com/maujabur/series-rider/blob/main/README.md#observabilidade-durante-o-playtest). [Relato técnico e validação](https://github.com/maujabur/deep-rider/blob/4ecb6a8/project/STATUS.md#shipyard--oceanographic-observation-snapshot-2026-12-24). Avaliar a experiência real antes de estabilizar um contrato compartilhado ou extrair implementação.
