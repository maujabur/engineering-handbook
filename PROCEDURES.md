# Procedimentos

## Recuperação remota de ESP32-S3 após entrada manual em download
**Busca:** boot preso, ROM, reset manual, watchdog, esptool.

O reset por watchdog foi demonstrado em bancada como alternativa ao reset convencional após entrada manual em download. A retenção de straps é uma explicação compatível com as observações, não uma causa eletricamente demonstrada.

Use a ferramenta [esp-recover](TOOLS.md#esp-recover--recuperação-de-esp32-s3-preso-em-modo-download) conforme documentação e precondições. Confirme a aplicação por teste externo após o reset. Não extrapole a outros chips.

**Evidência:** [ensaios de 16/12/2026](https://github.com/maujabur/embedded-9p/blob/95f7c95fb387914b7860115add7082e76e9a03a1/coordination/reports/20261216-0422_codex_m003j-watchdog.md). [Documentação Espressif](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/troubleshooting.html).

## Projetos openFrameworks fora da árvore do framework (Linux)
**Busca:** openFrameworks, OF_ROOT, config.make, Makefile, projeto externo, organização de código, addons, Project Generator.

**Finalidade:** manter o código de cada aplicação em sua categoria de projetos, independente da localização da instalação do framework, sem copiar a engine nem alterar seus Makefiles compartilhados.

**Procedimento:** preservar o projeto inicial e testar uma cópia em outra árvore. Na raiz do projeto, usar `make OF_ROOT="/caminho/absoluto/openFrameworks"` e `make OF_ROOT="/caminho/absoluto/openFrameworks" run`. Confirmada a configuração, definir em `config.make` (substituindo eventual definição anterior) uma variável como `OF_ROOT ?= $(HOME)/code/terceiros/openFrameworks`, ajustando-a à localização real. O operador permite sobreposição por ambiente ou pela linha de comando. Validar com `make` e `make run`. Para realocação de projetos com contextos Kiro, consultar [kiro-move](TOOLS.md#kiro-move--mover-projetos-preservando-conversas-do-kiro).

**Estado em 2026-12-20:** compilação e execução de uma cópia externa do Escalada confirmadas por saída de terminal fornecida pelo responsável. Sem `OF_ROOT`, o Makefile falhou ao resolver o caminho relativo padrão, como esperado. O responsável relatou sucesso após mover o projeto original e o framework e tornar a configuração permanente. A controladora física não estava disponível durante o primeiro ensaio; não equivale à homologação da instalação completa.

**Limitações:** verificação em Linux com GNU Make; não generalizar para Xcode, Visual Studio ou todas as versões do Project Generator. Auditar caminhos absolutos residuais, addons e artefatos de compilação; testar reconstrução limpa quando necessário. A documentação upstream desaconselha caminhos não convencionais pela fragilidade de referências relativas dos geradores.

**Referências:** [template Linux de Makefile](https://github.com/openframeworks/openFrameworks/blob/master/scripts/templates/linux64/Makefile), [config.make](https://github.com/openframeworks/openFrameworks/blob/master/scripts/templates/linux64/config.make) e [documentação do Project Generator](https://github.com/openframeworks/openFrameworks/blob/master/docs/projectgenerator.md).

## Cache offline de navegação em aplicações estáticas com múltiplas páginas
**Busca:** service worker, cache, PWA, GitHub Pages, offline, subdiretório, index.html, navegação, Rider.

**Problema:** normalizar toda navegação terminada em `/` ou `/index.html` para a página inicial faz uma segunda página (por exemplo, `calibration/`) sobrescrever a home no cache offline.

**Procedimento:** preservar a origem e o caminho da página; normalizar apenas o `index.html` terminal para a pasta correspondente. Remover query/hash da chave de navegação somente quando a resposta HTML é independente desses valores (como nas aplicações estáticas Rider, em que o JavaScript interpreta a query). Não generalizar para páginas cujo conteúdo depende da query. Manter chaves distintas para home e subpáginas, incluir os recursos de todas as páginas no precache e revisar o comportamento de fallback para páginas não armazenadas. Validar online e offline, na raiz e em subdiretório, alternando entre home e páginas auxiliares em ambas as ordens e com queries experimentais.

**Referência canônica:** [Deep Rider — offline e achados de calibração](https://github.com/maujabur/deep-rider/blob/main/project/CALIBRATION.md), [implementação de pageKey e fluxo network-first](https://github.com/maujabur/deep-rider/blob/d252690f18a8f627aa9454d57b0f1463cc5737ba/docs/sw.js).

**Estado em 2026-12-21:** corrigido no Deep Rider na revisão [2c3d4bd](https://github.com/maujabur/deep-rider/commit/2c3d4bd6a506f7d93314fc741442865bfb6998a3), com validação offline relatada pelo agente na Missão 001-H; não reexecutada independentemente. Revisar o kit offline de series-rider e demais consumidores antes de replicar; não se presume que todos tenham o mesmo defeito. O fallback para home em navegação não encontrada permanece uma decisão específica do Deep Rider, não uma regra geral.

## Identidade distinta de PWAs na mesma origem
**Busca:** PWA, manifest, id, GitHub Pages, aplicativos instalados, identidade, colisão, Chrome, offline, subdiretório.

**Problema:** `id: "./"` não distingue aplicativos publicados em subdiretórios da mesma origem. O identificador é resolvido relativamente à origem de `start_url`, enquanto `start_url` e `scope` relativos são resolvidos a partir da URL do manifesto. Aplicativos diferentes podem ser reconhecidos como a mesma instalação.

**Procedimento:** atribuir um `id` estável e exclusivo por aplicativo (por exemplo, `/deep-rider/`), manter `start_url` e `scope` relativos quando a distribuição precisa funcionar na raiz e em subdiretórios. Validar as URLs resolvidas e, em Chromium, o identificador calculado pelo navegador; testar coexistência de instalações. Não mudar IDs de aplicativos existentes sem uma estratégia de migração. Se a identidade anterior estava errada, orientar reinstalação e preservar os dados: não selecionar a opção de apagar dados do site ao desinstalar. LocalStorage é isolado por origem, não por caminho; usar chaves e nomes de cache distintos.

**Referência:** [Deep Rider — identidade PWA](https://github.com/maujabur/deep-rider/blob/main/project/INSTALL-IDENTITY.md) e [MDN — manifest id](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest/Reference/id).

**Estado em 2026-12-22:** colisão entre Série Rider e Deep Rider observada pelo proprietário no Chrome desktop. Correção publicada no [Deep Rider, 3c86563](https://github.com/maujabur/deep-rider/commit/3c86563); segundo relatório do agente, 379 testes unitários e 116/116 verificações das jornadas afetadas, incluindo o identificador calculado na raiz e em subdiretório. Coexistência após reinstalação em hardware real ainda não demonstrada. Correção dos demais Riders e do gerador offline compartilhado permanece pendente.

## Saída serial íntegra no USB Serial/JTAG do ESP32-S3 (Arduino-ESP32 2.0.x)
**Busca:** ESP32-S3, USB Serial/JTAG, HWCDC, Serial, CLI, perda de dados, truncamento, flush, FIFO, DTR, RTS, reset, pyserial, esptool, stub.

**Problema:** sob carga (várias tarefas escrevendo, respostas seguidas), o caminho de TX do HWCDC do Arduino-ESP32 2.0.17 perde e retém dados. Entram aí o ring buffer e o ISR, com ou sem `Serial.flush()`. `HWCDC::flush()` pode **descartar todo o buffer** se considerar o host desconectado após `tx_timeout_ms` sem progresso. Sem `flush`, o fim de cada resposta (pacote USB parcial) pode ficar retido até a próxima escrita. À parte disso, um cliente pyserial que baixava DTR/RTS logo após abrir a porta reiniciava a placa.

**Procedimento:** para TX, escrever diretamente na FIFO de hardware de 64 bytes (`usb_serial_jtag_ll_write_txfifo`), com `usb_serial_jtag_ll_txfifo_flush` quando a FIFO enche e ao fim de cada bloco. Usar uma única função de saída sob mutex e nunca chamar `Serial.print/write`. É o mesmo método do VFS do ESP-IDF para o console USB Serial/JTAG sem driver. Para "host ausente", desistir após ~50 ms sem progresso e não esperar nas escritas seguintes até a FIFO voltar a aceitar dados. RX continua pelo HWCDC (`Serial.available/read`). No cliente, manter DTR/RTS no padrão do Linux. **Medir** com um teste de estresse que conte totais de respostas (atrasadas × perdidas), não só o tempo por resposta.

**Estado em 2026-12-28:** *medido em bancada*, numa placa (StamPLC/Stamp-S3A), com `espressif32@6.9.0` (Arduino-ESP32 2.0.17), `ARDUINO_USB_MODE=1` e `ARDUINO_USB_CDC_ON_BOOT=1`.
- `write` + `flush` por linha: em 300 PING chegaram 280 linhas e 299 `OK`.
- Com TX direto: 1500/1500 PING sem perdas (máx. 6 ms), 60/60 HELP idênticos e 2000/2000 PING com telemetria intercalada. Com a porta fechada por 5 s, nenhuma tarefa travou.
- **A recomendação anterior desta entrada (`write` + `flush` por linha), registrada após um teste mais leve, está superada.**
- A causa interna foi inferida pela leitura de `HWCDC.cpp`; não foi isolada.

**Limitações:** não avaliado com Arduino-ESP32 3.x (HWCDC reescrito), com USB-OTG/TinyUSB, nem em outros chips. O TX direto pressupõe nenhum outro escritor na FIFO. Instalar o driver `usb_serial_jtag` do ESP-IDF 4.4 como alternativa deixou o console mudo e o stub do esptool sem resposta após o reset por RTS. A gravação só funcionou com `--no-stub` (observado uma vez). Para placa presa em download, ver [esp-recover](TOOLS.md#esp-recover--recuperação-de-esp32-s3-preso-em-modo-download).

**Referência canônica:** [decisão e medições](https://github.com/maujabur/rollercan-stamplc/blob/main/docs/decisions/0006-console-usb-serial-jtag.md), [implementação](https://github.com/maujabur/rollercan-stamplc/blob/dfd7b5c007fb6015d8093ee84b456b3d19ffa4dc/firmware/src/console.cpp), [teste de estresse](https://github.com/maujabur/rollercan-stamplc/blob/dfd7b5c007fb6015d8093ee84b456b3d19ffa4dc/tools/serial_stress.py). **Evidência:** [registro de bancada da Missão 002](https://github.com/maujabur/rollercan-stamplc/blob/dfd7b5c007fb6015d8093ee84b456b3d19ffa4dc/docs/experiments/2026-12-28-interface-local.md); registro anterior (superado): [Missão 001](https://github.com/maujabur/rollercan-stamplc/blob/4099ffb70e361378a1e6d64b9b77e789fa1f4847/docs/experiments/2026-12-28-bancada-sem-movimento.md).

## Fluxos pseudoaleatórios independentes por subsistema
**Busca:** PRNG, seed, semente, determinismo, simulação, procedural, replay, aleatoriedade, personagem, testes reproduzíveis.

**Problema:** vincular a sequência de decisões de todos os subsistemas à mesma semente (ou compartilhar um único gerador) pode fazer um cenário fixo repetir sempre a mesma escolha estocástica, ou tornar o cenário sensível a mudanças na ordem e quantidade de sorteios de outro subsistema.

**Procedimento:** atribuir um fluxo pseudoaleatório próprio a cada subsistema cuja reprodução ou evolução deva ser independente. Separar a semente que identifica o cenário das sementes de decisões que podem variar entre sessões. Quando a variabilidade é desejada, gerar uma nova semente efetiva na inicialização/reinício; aceitar sobreposição explícita para ensaios controlados. Registrar as sementes efetivas, versão, configuração e contexto temporal nos dados de observação. Derivar sementes determinísticas quando necessário, sem consumir o fluxo de outro subsistema. Testar tanto repetibilidade sob as mesmas condições quanto isolamento dos fluxos e distribuição das escolhas em várias sessões.

**Estado em 2026-12-28:** aplicado no Deep Rider ao A.M.I.C.O. ([Missão 014-B, d05f89b](https://github.com/maujabur/deep-rider/commit/d05f89b)). Antes, a semente geográfica padrão 7 produzia sempre 0,929 no primeiro sorteio de comunicação, bloqueando uma observação com chance nominal de 70%. Agora, a comunicação recebe uma semente própria por mergulho, inclusive após recarga/reinício, com opção explícita `?amicoseed=N` e registro da semente efetiva no snapshot P. Terreno, fauna e diretor ecológico mantêm seus fluxos. Segundo o relatório do agente, 120 mergulhos simulados produziram 72,5% de primeiras raspagens comunicadas; 459 testes automatizados e 57 verificações de navegador aprovados. O proprietário relatou ouvir a nova observação em playtest. Não houve reexecução independente desses testes pelo catalogador.

**Limitações:** separar fluxos não torna um snapshot um replay completo: a reprodução da sequência de decisões requer também a mesma versão, estado inicial, entradas e ordem temporal dos eventos que consomem o fluxo. Não é necessário variar sementes de subsistemas que precisam manter o cenário fixo. Não confundir aleatoriedade de simulação com geração de segredos.

**Referência canônica:** [Deep Rider — AMICO.md, Speech and silence](https://github.com/maujabur/deep-rider/blob/main/project/AMICO.md#speech-and-silence-mission-014-b). **Evidência:** [relatórios da Missão 014](https://github.com/maujabur/deep-rider/tree/d05f89b/project/reports/mission-014).

## Comparar duas revisões de uma simulação em Node e num dispositivo Android, com verificação de equivalência
**Busca:** desempenho, otimização, benchmark, comparação pareada, regressão, determinismo, equivalência bit a bit, Node, Chrome, Android, tablet, simulação.

**Problema:** medir uma otimização que deve preservar os resultados exige que a medição e a prova de equivalência saiam da mesma execução. Rodar uma revisão e depois a outra, em processos separados, mistura o efeito da mudança com a frequência, a temperatura, a compilação e a coleta de lixo do momento.

**Procedimento:** carregar as duas revisões no mesmo processo (ou na mesma página) e avançar as duas simulações, com a mesma semente e a mesma sequência de entradas, **alternando a cada passo qual vem primeiro**. Cronometrar cada passo. Comparar o estado completo (com todos os dígitos) a cada alguns passos e ao final; se algo divergir, a medição é inválida. Repetir em rodadas independentes e registrar a razão das medianas de cada rodada, além da média e do p95. Com relógio de 0,1 ms (Chrome sem isolamento de origem), a mediana de passos curtos é quantizada: use a média da razão. No aparelho, o roteiro de condução e as armadilhas de ADB e DevTools estão em [Ensaios de desempenho em aparelho Android físico](INFRASTRUCTURE.md#ensaios-de-desempenho-em-aparelho-android-físico-conduzidos-por-um-servidor-adb-e-devtools).

**Armadilhas observadas:** a ordem fixa favorece quem vai segundo; constantes de custo calibradas numa máquina erram na outra (o ponto em que uma grade espacial compensa foi de cerca de 190 indivíduos dispersos no servidor e de cerca de 60 no tablet); `pgrep -f` e `pkill -f` casam com o próprio comando que os contém. Para variantes que **não** são equivalentes, esta comparação não basta: veja o procedimento seguinte.

**Estado em 2026-12-31:** executado no Flock Lab (Missão 015) com servidor Linux (Node 20) e um Samsung SM-T225 (Chrome 159): 42 cenários em cada, todos idênticos, ganhos de 2% a 67% por passo. Repetido de forma independente pelo Deep Rider (Missão 019, outros scripts, mesmo aparelho): equivalência bit a bit em 14.400 passos em três configurações do oceano e custo por passo de 7% a 20% menor ([relatório](https://github.com/maujabur/deep-rider/blob/5f8d1f51fc1242175b0f350ed83356411571c98e/project/reports/mission-019/FLOCKIRO-REVIEW.md)). Um só modelo de aparelho. Relato dos agentes; não reexecutado pelo catalogador.

**Referência canônica:** [qa/custo-par.mjs](https://github.com/maujabur/flock-lab/blob/main/qa/custo-par.mjs), [qa/custo-tablet.cjs](https://github.com/maujabur/flock-lab/blob/main/qa/custo-tablet.cjs), [MEDICOES.md, Missão 015](https://github.com/maujabur/flock-lab/blob/main/MEDICOES.md#missão-015); Deep Rider: `tools/tablet-ab.cjs` e `tools/flock-equivalence.mjs` ([PROFILING.md](https://github.com/maujabur/deep-rider/blob/main/project/PROFILING.md)).

## Avaliar uma otimização que altera o comportamento de uma simulação (equivalência numérica versus propriedades preservadas)
**Busca:** aproximação, otimização com perda, fidelidade, comportamento emergente, critérios de aceitação, pré-registro, múltiplas sementes, tamanho de efeito, resultado negativo, simulação, boids, percepção, custo por passo.

**Problema:** uma otimização que muda trajetórias não pode ser julgada por igualdade bit a bit, nem por impressão visual. Sem critérios fixados de antemão, o limite de aceitação tende a ser ajustado depois de ver o resultado.

**Procedimento:**
1. **Registrar antes de medir** as hipóteses, as métricas e os critérios de aceitação (commit próprio, anterior aos ensaios). Rotular o que for decidido depois como pós-hoc.
2. **Separar duas perguntas:** a equivalência numérica (idêntico ou não) e a preservação das propriedades que importam (coesão, dispersão, fragmentação, reencontro, resposta a estímulos, predadores e obstáculos, habituação, estabilidade em sessões longas). Uma aproximação pode ser aceita se for caracterizada e deliberada; uma equivalência numérica não garante que o custo compense.
3. **Comparar com a mesma semente, a mesma sequência de estímulos e o mesmo número de passos**, com dezenas de sementes (40 no caso observado). Padronizar a diferença pela variação entre sementes da referência (d de σ₀) e adicionar uma regra de segurança para métricas de risco (por exemplo, sobreposições e velocidades). Dar a mudança física relativa ao lado do d, que sozinho pode ocultar efeitos pequenos mas relevantes.
4. **Medir custo em processo novo por célula**, com aquecimento longo (400 passos): um processo único para a matriz inteira e 60 passos de aquecimento fizeram a variante parecer até 2 vezes mais lenta. Incluir uma configuração de controle idêntica à referência para detectar deriva. Guardar campos de cache em um registro, não no objeto do indivíduo: 19 campos extras levaram o objeto ao modo dicionário do V8 e deixaram o passo cerca de 60% mais lento.
5. **Determinismo independente da velocidade da máquina:** a fase de reavaliação deve depender do passo e do identificador, nunca do relógio.
6. **Rodadas de comportamento** não dependem de velocidade: usar prioridade mínima (`nice -n 19`) e núcleos de eficiência; rodadas de custo, núcleo fixo (`taskset`). Registrar interferência de outros agentes e repetir as células afetadas.
7. **Preservar também os resultados negativos e as variantes descartadas**, com o motivo: outro consumidor pode ter um cenário em que servem.

**Estado em 2026-12-31:** aplicado no Flock Lab (Missão 016), com 27 configurações, 7 cenários e 40 sementes, mais ensaios de divergência, estabilidade de 20 minutos, determinismo e alocação. Reavaliar a percepção em frequência menor que a integração reduz o custo líquido a cerca de 0,3 a 0,5 do da referência em cenários sociais densos, mas só uma variante que preserva a velocidade e o centroide individuais (`FP`) manteve a fidelidade em stride 2; no cenário do Deep Rider (oceano) o ganho foi de 5% a 16% e a variante de lista curta chegou a custar até 96% mais. O resultado foi aprovado como investigação experimental; a investigação da evitação (`A2e`, `A4e`) ficou para missão futura no aparelho físico. Evidência do agente, sem reexecução independente.

**Limitações:** quarenta sementes só certificam diferenças da ordem de 0,5 σ₀ quando a diferença é pequena; o protocolo classifica efeitos, não demonstra equivalência. Métricas medem só o que se pensou em medir, e a validação visual humana permanece pendente. Os critérios numéricos (por exemplo, 40% de ganho como "significativo") são deste caso; calibre-os para outro projeto.

**Referência canônica:** [PERCEPCAO-TEMPORAL.md](https://github.com/maujabur/flock-lab/blob/fc0dc91/PERCEPCAO-TEMPORAL.md) (protocolo registrado no commit [8be9db3](https://github.com/maujabur/flock-lab/commit/8be9db3)), [qa/percepcao/](https://github.com/maujabur/flock-lab/tree/fc0dc91/qa/percepcao) e [qa/resultados-016/](https://github.com/maujabur/flock-lab/tree/fc0dc91/qa/resultados-016) (dados brutos).

