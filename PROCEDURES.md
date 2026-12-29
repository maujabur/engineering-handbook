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
**Busca:** ESP32-S3, USB Serial/JTAG, HWCDC, Serial, CLI, perda de dados, truncamento, flush, DTR, RTS, reset, pyserial.

**Problema:** em uma CLI serial, rajadas de várias `Serial.print` pequenas (ex.: um HELP de ~2,4 kB) chegavam com trechos perdidos ao terminal, com a placa conectada. Separadamente, um cliente pyserial que baixava DTR/RTS logo após abrir a porta reiniciava a placa.

**Procedimento:** compor cada linha num buffer e emiti-la com uma única `Serial.write` seguida de `Serial.flush()`. Aumentar o buffer de TX (`Serial.setTxBufferSize(4096)` antes de `begin`) e usar um timeout de TX curto e não nulo (`Serial.setTxTimeoutMs(50)`). Sem terminal conectado, o HWCDC descarta os dados sem bloquear. No cliente, manter DTR/RTS no estado padrão do Linux, sem baixá-los. Confirmar pela ausência do banner `ESP-ROM` ao abrir a porta e por uma captura bruta (`stty raw` + `cat`), que separa defeito do firmware de defeito do cliente.

**Estado em 2026-12-28:** *observado e corrigido em bancada* numa placa (StamPLC/Stamp-S3A), com Arduino-ESP32 2.0.17 (`espressif32@6.9.0`), `ARDUINO_USB_MODE=1` e `ARDUINO_USB_CDC_ON_BOOT=1`. A causa interna no HWCDC não foi isolada; a correção é empírica.

**Limitações:** não avaliado com Arduino-ESP32 3.x, com USB-OTG/TinyUSB CDC, nem em outros chips ou sistemas operacionais. Outros terminais podem manipular DTR/RTS de forma diferente. Para placa presa em modo download, ver [esp-recover](TOOLS.md#esp-recover--recuperação-de-esp32-s3-preso-em-modo-download).

**Referência canônica:** [implementação do sink serial](https://github.com/maujabur/rollercan-stamplc/blob/4099ffb70e361378a1e6d64b9b77e789fa1f4847/firmware/src/service.cpp), [configuração da porta](https://github.com/maujabur/rollercan-stamplc/blob/4099ffb70e361378a1e6d64b9b77e789fa1f4847/firmware/src/board.cpp), [cliente rcl.py](https://github.com/maujabur/rollercan-stamplc/blob/4099ffb70e361378a1e6d64b9b77e789fa1f4847/tools/rcl.py). **Evidência:** [registro de bancada](https://github.com/maujabur/rollercan-stamplc/blob/4099ffb70e361378a1e6d64b9b77e789fa1f4847/docs/experiments/2026-12-28-bancada-sem-movimento.md).

## Fluxos pseudoaleatórios independentes por subsistema
**Busca:** PRNG, seed, semente, determinismo, simulação, procedural, replay, aleatoriedade, personagem, testes reproduzíveis.

**Problema:** vincular a sequência de decisões de todos os subsistemas à mesma semente (ou compartilhar um único gerador) pode fazer um cenário fixo repetir sempre a mesma escolha estocástica, ou tornar o cenário sensível a mudanças na ordem e quantidade de sorteios de outro subsistema.

**Procedimento:** atribuir um fluxo pseudoaleatório próprio a cada subsistema cuja reprodução ou evolução deva ser independente. Separar a semente que identifica o cenário das sementes de decisões que podem variar entre sessões. Quando a variabilidade é desejada, gerar uma nova semente efetiva na inicialização/reinício; aceitar sobreposição explícita para ensaios controlados. Registrar as sementes efetivas, versão, configuração e contexto temporal nos dados de observação. Derivar sementes determinísticas quando necessário, sem consumir o fluxo de outro subsistema. Testar tanto repetibilidade sob as mesmas condições quanto isolamento dos fluxos e distribuição das escolhas em várias sessões.

**Estado em 2026-12-28:** aplicado no Deep Rider ao A.M.I.C.O. ([Missão 014-B, d05f89b](https://github.com/maujabur/deep-rider/commit/d05f89b)). Antes, a semente geográfica padrão 7 produzia sempre 0,929 no primeiro sorteio de comunicação, bloqueando uma observação com chance nominal de 70%. Agora, a comunicação recebe uma semente própria por mergulho, inclusive após recarga/reinício, com opção explícita `?amicoseed=N` e registro da semente efetiva no snapshot P. Terreno, fauna e diretor ecológico mantêm seus fluxos. Segundo o relatório do agente, 120 mergulhos simulados produziram 72,5% de primeiras raspagens comunicadas; 459 testes automatizados e 57 verificações de navegador aprovados. O proprietário relatou ouvir a nova observação em playtest. Não houve reexecução independente desses testes pelo catalogador.

**Limitações:** separar fluxos não torna um snapshot um replay completo: a reprodução da sequência de decisões requer também a mesma versão, estado inicial, entradas e ordem temporal dos eventos que consomem o fluxo. Não é necessário variar sementes de subsistemas que precisam manter o cenário fixo. Não confundir aleatoriedade de simulação com geração de segredos.

**Referência canônica:** [Deep Rider — AMICO.md, Speech and silence](https://github.com/maujabur/deep-rider/blob/main/project/AMICO.md#speech-and-silence-mission-014-b). **Evidência:** [relatórios da Missão 014](https://github.com/maujabur/deep-rider/tree/d05f89b/project/reports/mission-014).
