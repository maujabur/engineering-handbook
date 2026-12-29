# Componentes e protocolos

## Launcher genérico de aplicações
**Busca:** launcher, inicialização, aplicações dedicadas, Linux, exemplos HTML, subtree.

**Finalidade:** reutilizar o mecanismo de lançamento de aplicações entre projetos, com contratos explícitos e exemplos de integração.

**Referência canônica:** [app-launcher e contratos](https://github.com/maujabur/app-launcher/blob/main/LEIA-ME.md) (acesso restrito). Distribuição local por Git subtree com versão e commit fixos. Configuração e scripts de entrada ficam no consumidor.

**Aplicabilidade:** sites estáticos offline em Linux e Windows, com modo palco opcional. [Sky Rider](https://github.com/maujabur/sky-rider/commit/e6c5fa183a50ce26ed99e04bbf1ca54310584007) e [River Rider](https://github.com/maujabur/river-rider/commit/451732f13d622ad540525578ec2c83412ea1cd73) incorporaram v0.2.0 via subtree. Ao migrar de v0.1.0, atualize os adaptadores conforme a documentação canônica. Laser-46 mantém scripts próprios.

**Estado em 2026-12-16:** [v0.2.1](https://github.com/maujabur/app-launcher/tree/v0.2.1) com diagnóstico independente e autoplay solicitado por padrão no modo palco da demo e do modelo. HTTP local, persistência, políticas de autoplay e integração verificados em Linux com Chrome headless. [Validação física e regressão de autoplay](https://github.com/maujabur/app-launcher/blob/v0.2.1/docs/autoplay.md). O operador confirmou inicialização normal e modo palco pelo pendrive em Linux e Windows. Com AUDIO_AUTOPLAY=yes, confirmou também autoplay em modo palco nos dois sistemas.

## Contratos MQTT de controle e telemetria
**Busca:** MQTT, estado, comando, QoS, LWT, telemetria, integração.

**Finalidade:** compartilhar contratos de comunicação entre sistemas de controle e consumidores de estado.

**Referências:** [ecoprimos-protocol](https://github.com/maujabur/ecoprimos-protocol), [TeleSystem](https://github.com/Telecafezinho/TeleSystem). Consultar contratos e versões nos projetos; generalização em andamento, sem presumir equivalência entre implementações.

## Arbitragem manual/controlada
**Busca:** comando manual, controle remoto, set/reset, arbitragem, firmware.

**Finalidade:** núcleo de arbitragem de comandos para módulos de controle. [command-core](https://github.com/maujabur/command-core) — candidato a reutilização; verificar interfaces, maturidade e requisitos de segurança na origem.

## Servidor 9P embarcado
**Busca:** 9P2000, ESP32, Linux, v9fs, GPIO, sistema de arquivos remoto.

**Finalidade:** expor recursos embarcados por uma interface de sistema de arquivos. [embedded-9p](https://github.com/maujabur/embedded-9p). Protótipo funcional em bancada; autenticação, desempenho temporal e recuperação de rede ainda requerem trabalho. Não presumir adequação a controle crítico ou redes não confiáveis.

## Frigate: observações de câmeras IP (pessoas, zonas, contagem) por MQTT
**Busca:** Frigate, detecção de pessoas, ocupação, zona, contagem, câmera IP, RTSP, MQTT, OpenVINO, Quick Sync, VAAPI, Docker, sem nuvem.

**Finalidade:** obter observações estruturadas de câmeras IP e publicá-las por MQTT com processamento local. Avaliado como fonte de observações para automação de instalações e exposições, não como NVR.

**Referência canônica:** [documentação do Frigate](https://docs.frigate.video/) e [releases](https://github.com/blakeblackshear/frigate/releases). Consulte a versão local antes de reutilizar.

**Estado em 2026-12-16: avaliação em bancada, não validado para produção.** Frigate 0.18.4 em Docker, CPU Intel de 13ª geração com GPU integrada, uma câmera H.264 de 704x480 e uma segunda de 640x360 (detecção a 5 FPS, sem gravação nem snapshots).
- *Verificado:* decodificação por hardware (e por software como alternativa) e inferência OpenVINO na GPU integrada; ~11 ms por inferência; ~32% de um núcleo com uma câmera e ~43% com duas (+0,56 GiB de RAM); 60 min com uma câmera e 30 min com duas sem quedas usando Quick Sync; eventos, contagens por câmera e por zona e objetos estacionários rastreados por mais de 20 min; operação sem JPEG no MQTT; latência do quadro até o MQTT ~0,24 s (exclui o atraso da câmera); estado inicial por MQTT (`frigate/onConnect` → `camera_activity`); API HTTP autenticada.
- *Documentado, não avaliado:* outras classes de objetos, reconhecimento facial e de placas, gravação, `inertia` e `loitering_time` de zonas, autenticação e ACL do broker.
- *Não avaliado:* precisão em ambiente real, contagem de entradas e saídas, operação por dias (observação de 24 h em curso), latência fim a fim, operação com a internet bloqueada.

**Limitações e armadilhas observadas:**
- `preset-vaapi` com iGPU Intel derrubou o ffmpeg a cada poucos minutos (`Failed to sync surface`), também fora do Frigate. `preset-intel-qsv-h264` e decodificação por software ficaram estáveis. Causa raiz não investigada; sem evidência para atribuir ao driver ou à câmera.
- Contagem 0 não distingue "sem pessoas" de "sem observação". Contagens são publicadas só na mudança e não são retidas; falhas do stream não as zeram. Use `frigate/available`, `<cam>/status/detect` (heartbeat de 10 s), `<cam>/detect/state` e `frigate/onConnect`. Com o stream congelado, `status/detect` levou ~19 s para indicar `offline` e `process_fps` do `/api/stats` continuou normal.
- Sem gravação nem snapshots, `/api/events` fica vazio; não há rota HTTP de objetos ativos. Reinício completo deixa objetos sem evento `end` e muda os IDs; reinício só do ffmpeg preservou o ID.
- O Frigate não conta entradas e saídas; IDs fragmentam, então contar eventos `new` superestima. A contagem em zona usa a base da caixa e oscila com oclusão parcial.
- O JPEG do objeto é publicado no MQTT com `retain` por padrão. Desligue com `cameras.<cam>.mqtt.enabled: false` e limpe o que já foi publicado.
- O Frigate só substitui variáveis `{FRIGATE_*}` na configuração. Com `cap_drop: ALL` é preciso devolver CHOWN, DAC_OVERRIDE, FOWNER, SETUID, SETGID e KILL. A senha inicial do `admin` aparece uma única vez no log; `auth.reset_admin_password: true` gera outra.
- Com `preset-intel-qsv-h264`, uma câmera H.264 de 640x360 a 15 fps entregou os quadros ao Frigate em rajadas (~5 quadros por segundo em lote, pausas de ~900 ms) e ~10% foram descartados na fila de captura (`skipped_fps` ~0,5), enquanto outra câmera de 704x480 a 30 fps ficou regular e sem descartes. **Origem isolada experimentalmente** no caminho `h264_qsv` + `vpp_qsv` com esse stream: os pacotes chegam suaves ao restream (maior intervalo 183 ms) e a decodificação por software não teve pausas acima de 500 ms; no Frigate, o software reduziu os descartes a ~1% (10 min), sem custo visível de CPU. `-async_depth 1` não resolveu. **Causa interna do decodificador não investigada** (hipóteses: timestamps RTP quantizados em 50 ms, `yuvj420p`).
- Inicialização: após reiniciar o Frigate, `frigate/available` volta a `online` ~8,5 s depois do `stopped`, as contagens 0 e `objects: []` aparecem em ~10 a 12 s e o primeiro heartbeat `status/detect` só em ~20 s; nesse intervalo, 0 e `[]` não são observações. Pedidos a `frigate/onConnect` com o Frigate parado não são enfileirados.
- `frigate/onConnect` responde em `frigate/camera_activity` (não retido, sem carimbo de tempo, com `objects[]` e `config`): é broadcast sem identificador do solicitante, sem coalescência e sem limite de taxa (5 pedidos simultâneos geram 5 respostas; N consumidores recebem N respostas por rodada). Assinar antes de pedir.
- Stream congelado: não há sinal nativo antes de ~20 s sem quadros; `status/detect` publica `offline` uma vez e depois silencia até o processo ser substituído; `process_fps` não zera; `camera_fps` em `/api/stats` zera com ~34 s (cache de ~16 s). Reinício só do ffmpeg preserva o ID do objeto; reinício completo muda o ID e deixa o objeto sem `end`.

**Evidência:** relatórios do laboratório de 2026-12-16 (repositório local sem remoto; dados brutos privados), incluindo medições de inicialização, disponibilidade, `onConnect` e congelamento de stream. Reproduza com a versão, o hardware e as câmeras locais.

## go2rtc: restream de câmeras (embutido no Frigate)
**Busca:** go2rtc, restream, RTSP, uma conexão por câmera, proxy de vídeo, WebRTC.

**Finalidade:** reexportar o stream de uma câmera para vários consumidores com uma única conexão à câmera, útil quando a câmera limita conexões RTSP simultâneas. Vem integrado ao Frigate.

**Referência canônica:** [go2rtc](https://github.com/AlexxIT/go2rtc) e [restream no Frigate](https://docs.frigate.video/configuration/restream).

**Estado em 2026-12-16:** *verificado* apenas como restream interno do Frigate 0.18.4 (RTSP local consumido pelo ffmpeg do Frigate, duas câmeras, sem erros); com a origem inacessível, o Frigate reportou `status/detect offline`. *Não avaliado:* uso independente, WebRTC e HLS, vários consumidores, reconexão prolongada.

**Limitações:** a API (1984) e o RTSP (8554) não têm autenticação por padrão; não publique no host. Não justifica registro próprio fora do Frigate sem uso independente.

## Estação declarativa de calibração de aplicações
**Busca** por calibração, parâmetros de URL, perfis JSON, BroadcastChannel, janela independente, operação offline e histórico de experimentos.

**Quando usar.** Uma aplicação estática precisa experimentar valores sem publicar novos padrões. Um catálogo declara tipos, limites, unidades e possibilidade de aplicação ao vivo. Os padrões vêm da configuração da aplicação. Use o mesmo catálogo no painel, na importação e na validação final pelo consumidor. Separe o rascunho local dos perfis nomeados, confirme substituições e mantenha experimentos históricos em arquivos de dados.

**Ligação local opcional.** A janela do jogo é a autoridade sobre o estado efetivo. Uma janela de operação independente usa BroadcastChannel por sessão, com identificação de cliente, verificação de versão, revisão e confirmação. Aplique lotes validados antes do próximo quadro apenas para parâmetros que o consumidor relê. Deixe os demais pendentes para nova partida. Separe os valores solicitados dos confirmados. Limite o histórico de mudanças e associe cada lote aplicado ao passo da simulação. Evite reenviar ajustes antigos ao reconectar.

**Foco e continuidade.** Mantenha o código e o estado da sessão visíveis nas duas janelas. Libere comandos momentâneos na troca de foco. Se a aplicação permitir manter uma seleção persistente, confira diretamente o foco da janela vinculada e a visibilidade das duas páginas. Uma conexão ativa no canal não comprova foco. Na dúvida, cancele sem restaurar o valor ao voltar.

**Validação.** Teste o efeito de um lote nos consumidores finais, inclusive valores derivados, materiais, sombras e buffers. Reutilize recursos e descarte os substituídos uma única vez. Mantenha pendentes os ajustes que exigiriam reconstruir uma simulação com memória sem uma API pública que preserve o estado.

**Fonte e evidência.** [Contrato, catálogo e operação](https://github.com/maujabur/deep-rider/blob/main/project/CALIBRATION.md) e [testes](https://github.com/maujabur/deep-rider/blob/main/project/TESTING.md). O núcleo em `docs/tuning/` recebe catálogo e integração do consumidor. Em 2026-12-27 UTC, o Deep Rider validou a [estação](https://github.com/maujabur/deep-rider/commit/3b14297) e a [janela ao vivo](https://github.com/maujabur/deep-rider/commit/943b0f17730460c263b70835d1ceb8b8becf335c) no Chrome local. Entre as verificações estão reconexão offline, manutenção da identidade de uma residente, desfazer, separação de pendências e registros de observação. A estação comum funciona sem o jogo conectado. O [teste de foco e iluminação](https://github.com/maujabur/deep-rider/blob/32221d7e828ea1e48e89bbc777642433d4304edb/tools/playtest/run.cjs) usou uma janela real com transições de foco emuladas e conferiu os efeitos da calibração no renderizador.

**Limites.** As janelas devem compartilhar origem e partição de armazenamento. É preciso permitir pop-ups. O identificador encaminha mensagens e não autentica operadores. Suspensão de abas pode atrasar a aplicação. A validação usou janelas automatizadas e telas emuladas. Posicionamento em dois monitores físicos, sobreposição móvel e adoção por outro jogo continuam sem validação. Manter no repositório de origem até um segundo consumidor justificar a extração. Ver também o cache de navegação de múltiplas páginas em [PROCEDURES.md](PROCEDURES.md).

## Núcleo de simulação coletiva (Flock Lab)
**Busca:** simulação coletiva, boids, cardume, fauna, comportamento emergente, residência, territorialidade, interesse, habituação, calibração ao vivo, percepção, obstáculos, relevo, entidade externa, determinismo, snapshot, replay, JavaScript, offline, Rider.

**Finalidade:** reutilizar em jogos e instalações uma simulação de populações heterogêneas, sem navegador nem renderização: percepção seletiva, modelos de locomoção (inclusive natação), sinais, entidades controladas por outro sistema, região ativa móvel, obstáculos e relevo, e memória experimental (presets, snapshots e replays determinísticos).

**Referência canônica:** [Flock Lab, INTEGRACAO.md](https://github.com/maujabur/flock-lab/blob/main/INTEGRACAO.md) e as [notas de versão](https://github.com/maujabur/flock-lab/blob/main/NOTAS-DE-VERSAO.md). Distribuição local por **cópia versionada** (`qa/vendor.mjs`, com manifesto e hashes), nunca editada no consumidor. Módulos ES puros e sem dependências. Importe somente `api.mjs`. Uso autorizado nos projetos Rider ([LICENCA.md](https://github.com/maujabur/flock-lab/blob/main/LICENCA.md)), sem licença pública.

**Estável em 2026-12-27** · [v0.7.0](https://github.com/maujabur/flock-lab/tree/v0.7.0) (API 1.7, memória 1.9, dinâmica flock-013). [Calibração ao vivo](https://github.com/maujabur/flock-lab/blob/main/INTEGRACAO.md#calibração-ao-vivo) por lote de perfis com interesse declarado. Preserva identidade e memória individual, mantém instâncias isoladas e registra edições no replay. [Ensaio](https://github.com/maujabur/flock-lab/blob/v0.7.0/MEDICOES.md#persistência-ao-vivo) com fonte pontual e regressão dos 24 experimentos da v0.6.0. [Exemplo mínimo](https://github.com/maujabur/flock-lab/blob/v0.7.0/examples/calibracao.mjs). Leitores 1.8 não aceitam arquivos 1.9. A banca aprovou a integração da candidata no Deep Rider após avaliação humana. O [parecer](https://github.com/maujabur/flock-lab/blob/v0.7.0/MEDICOES.md#parecer-de-integração-no-deep-rider) relata seis identidades preservadas e fração restante de interesse de 6,0982%, conforme a previsão. A calibração ecológica definitiva permanece aberta.

**Versão anterior em 2026-12-26** · [v0.6.0](https://github.com/maujabur/flock-lab/tree/v0.6.0) (API 1.6, memória 1.8, dinâmica flock-013). Catálogos JS/JSON validados e isolados por simulação. O consumidor define postos e ocupantes efêmeros. Perfis podem combinar retorno, interesse com habituação e resposta à posição de uma fonte percebida. A leitura opcional separa intenções e deslocamento. O [exemplo 3D](https://github.com/maujabur/flock-lab/blob/v0.6.0/examples/donzela.mjs) e as [medições](https://github.com/maujabur/flock-lab/blob/v0.6.0/MEDICOES.md#residência-e-resposta-territorial) cobrem casco esférico, rochas, replay e regressão dos 24 experimentos da v0.5.0.

**Uso anterior** · Deep Rider incorporou v0.1.0 (playtest humano aprovado) e [v0.2.0](https://github.com/maujabur/deep-rider/commit/190bb03) (sólidos e buffers reutilizáveis; 378 testes unitários e quatro baterias de playtest relatadas). Deep Rider adotou a v0.4.0 em [b840725](https://github.com/maujabur/deep-rider/commit/b840725), com oceano em uma instância e catálogo próprio (`docs/fauna-catalog.js`), equivalente ao interno. Segundo [STATUS.md nessa revisão](https://github.com/maujabur/deep-rider/blob/b840725/project/STATUS.md), 396 testes unitários aprovados; nas baterias de navegador houve falhas intermitentes de câmera e posição do terminal, aprovadas em repetições isoladas. Validação humana da nova integração pendente; sem segundo consumidor real.

**Limitações:** a população é limitada a 2.000 indivíduos. O custo do laço social cresce com a densidade (cerca de 30 ms por passo com 2.000 densos). Reprodução exata só no mesmo ambiente JavaScript e dinâmica. Um relevo fornecido por função não pode ser guardado em arquivo, e a reprodução depende de o consumidor entregar o mesmo provedor. Sólidos limitados a esferas, campo de altura e zonas esféricas; corpos alongados aproximados por três esferas. Contatos sem solução podem ocorrer em geometrias sobrepostas e o desvio não planeja rotas; em rochas densas com 2.000 indivíduos, 21,4 ms por passo no ensaio relatado. O consumidor pode definir espécies, perfis e experimentos usando os mecanismos existentes, sem código executável nos catálogos. O resumo identifica definições, mas não as autentica. O laboratório importa catálogos, mas não os edita. Manter no repositório de origem até um segundo consumidor justificar extração ou uma biblioteca separada.

## Identidade de PWAs na mesma origem
**Busca:** PWA, manifesto, id, GitHub Pages, app instalado, colisão de identidade, offline, Rider.

**Problema e solução:** aplicações em subdiretórios da mesma origem não devem compartilhar `id: "./"`, pois a identidade é resolvida a partir da origem de `start_url`. Definir um caminho explícito e estável `/<id>/` por aplicativo; manter `start_url` e `scope` relativos quando a aplicação também roda em servidor local. Não confundir identidade, cache e endereço de lançamento.

**Referência canônica:** [kit offline da Série Rider](https://github.com/maujabur/series-rider/tree/main/tools/offline), [diagnóstico do Deep Rider](https://github.com/maujabur/deep-rider/blob/main/project/INSTALL-IDENTITY.md) e [documentação do Chrome](https://developer.chrome.com/docs/capabilities/pwa-manifest-id).

**Estado em 2026-12-23:** Deep Rider já tinha identidade própria com validação Chrome relatada. Série Rider, Sky Rider, River Rider e Street Rider receberam IDs próprios e testes de regressão; o kit agora deriva a identidade do identificador do aplicativo. Testes focalizados de resolução de URL e geração de manifesto aprovados. Instalações antigas do Chromium com a identidade compartilhada são distintas das novas; reinstalar sem solicitar a limpeza dos dados do site. Não foi validada a migração de instalações físicas.

## M5Stack Unit RollerCAN (U188) por CAN a partir do StamPLC
**Busca:** RollerCAN, Roller485, U188, BLDC, FOC, motor, CAN, TWAI, StamPLC, ESP32-S3, motion control, M5Stack, firmware legado, háptico, detente.

**Finalidade:** comandar e ler o RollerCAN por CAN 2.0B (29 bits, 1 Mbit/s) com CLI serial em unidades físicas, escritas confirmadas por leitura, lista de permissão (nada persistente no motor) e saída desabilitada no boot. Núcleo C++ independente de Arduino, testado no host.

**Referência canônica:** [rollercan-stamplc](https://github.com/maujabur/rollercan-stamplc): [CLI](https://github.com/maujabur/rollercan-stamplc/blob/main/docs/cli.md), [resumo do protocolo](https://github.com/maujabur/rollercan-stamplc/blob/main/docs/references/protocolo-can.md), [segurança](https://github.com/maujabur/rollercan-stamplc/blob/main/docs/seguranca.md), [firmware interno](https://github.com/maujabur/rollercan-stamplc/blob/main/docs/references/firmware-interno.md). Fontes do fabricante e versões consultadas em [referências](https://github.com/maujabur/rollercan-stamplc/blob/main/docs/references/referencias.md).

**Aplicabilidade:** StamPLC (CAN TX GPIO 42, RX GPIO 43), PlatformIO `espressif32@6.9.0` (Arduino-ESP32 2.0.17), RollerCAN em modo CAN. Os exemplos da biblioteca M5Unit-Roller usam GPIO 16/17, que não servem para o StamPLC. A biblioteca oficial não foi usada no build por bloquear por longos períodos e misturar códigos de erro com valores ([decisão](https://github.com/maujabur/rollercan-stamplc/blob/main/docs/decisions/0002-biblioteca-vs-driver-proprio.md)).

**Estado em 2026-12-28 (uma unidade):**
- *Validado em bancada pelo agente, somente leitura:* descoberta, leitura de modo, saída, telemetria, tensão e PID a 1 Mbit/s; 2 timeouts em 5700 quadros em ~8 min, `bus_errors=0`.
- *Validado em bancada pelo agente, por quadros:* o motor testado **não responde à consulta de status `0x02`** e devolve dados zerados, sem eco do índice, para `0x7060+` (versão e UID). É o comportamento do código V2 publicado. Firmware **anterior ao V3** (inferido; número exato não legível por CAN). O host detecta e opera em modo legado.
- *Observado pelo operador, qualitativo:* velocidades baixas inconstantes com o PID de fábrica; no **modo posição não há limite de velocidade** (a saída do PID de posição é corrente, limitada só por `0x7017`, como confirma o código); 30 mA quase giram o eixo sem carga; testes de perda de cabo e de watchdog funcionaram; o corte de alimentação para o motor.
- *Medido pelo operador, com log:* o contador do modo ENCODER (`0x7033`) é o **índice de detente** do modo háptico (SmartKnob), não um ângulo: 220 em ~5 voltas (~44 por volta; código: 43,8). Sem torque com a saída OFF; com torque após ENABLE.
- *Simulado apenas:* detecção de stall com a saída ON em firmware legado.

**Limitações:** um DISABLE não chega ao motor se o barramento cair; a parada garantida é cortar a alimentação. Em firmware < V3, os bits de falha com a saída OFF são desconhecidos. Movimento sem instrumentação até esta data. Atualização do firmware interno não avaliada.

**Evidências:** [CAN a 12 V e diagnóstico por TRACE](https://github.com/maujabur/rollercan-stamplc/blob/4099ffb70e361378a1e6d64b9b77e789fa1f4847/docs/experiments/2026-12-28-bancada-12v.md), [primeiros movimentos](https://github.com/maujabur/rollercan-stamplc/blob/4099ffb70e361378a1e6d64b9b77e789fa1f4847/docs/experiments/2026-12-28-primeiros-movimentos.md), [relatório da missão](https://github.com/maujabur/rollercan-stamplc/blob/4099ffb70e361378a1e6d64b9b77e789fa1f4847/docs/missions/001-relatorio-avaliacao.md).

## StamPLC: PWR-CAN e PWR-485 alimentados pela entrada DC
**Busca:** StamPLC, PWR-CAN, PWR-485, XT30, alimentação, USB, tensão, INA226, RollerCAN, Roller485.

**Problema:** os conectores PWR-CAN e PWR-485 do StamPLC repassam diretamente a entrada DC da placa (6–36 V). Alimentada só por USB, a placa funciona, mas os periféricos do barramento recebem tensão insuficiente e não respondem. Sem um nó ativo para dar ACK, o host vê erros de barramento. No outro extremo, uma entrada acima da faixa do periférico (RollerCAN: 6–16 V) pode danificá-lo.

**Procedimento:** alimentar o StamPLC pela entrada DC dentro da faixa do periférico (ex.: 12 V para Roller). Para verificar, ler a tensão de entrada no INA226 interno (I²C 0x40, SDA 13, SCL 15, registrador 0x02, LSB 1,25 mV, somente leitura).

**Estado em 2026-12-28:** a ligação direta entre entrada e PWR-CAN é *documentada pelo fabricante* ([página do StamPLC](https://docs.m5stack.com/en/core/StamPLC), nota de alimentação). *Medido em bancada:* 4,38 V na entrada com USB apenas, com o RollerCAN sem resposta em 1M, 500k e 125k; 11,98 V com fonte DC, com o RollerCAN respondendo. Uma placa.

**Referência canônica:** [leitura do INA226 em rollercan-stamplc](https://github.com/maujabur/rollercan-stamplc/blob/main/firmware/src/board.cpp). **Evidência:** [sem movimento, só USB](https://github.com/maujabur/rollercan-stamplc/blob/4099ffb70e361378a1e6d64b9b77e789fa1f4847/docs/experiments/2026-12-28-bancada-sem-movimento.md), [a 12 V](https://github.com/maujabur/rollercan-stamplc/blob/4099ffb70e361378a1e6d64b9b77e789fa1f4847/docs/experiments/2026-12-28-bancada-12v.md).
