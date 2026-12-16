# Ferramentas

## esp-recover — recuperação de ESP32-S3 preso em modo download
**Busca:** ESP32, ROM, boot, reset, watchdog, USB Serial/JTAG, esptool, gravação.

**Problema:** após entrada manual em download, o reset convencional pode deixar o chip na ROM. O reset explícito por watchdog recuperou a aplicação na bancada.

**Aplicabilidade:** Linux, ESP32-S3 com USB Serial/JTAG nativo, esptool 4.14.x ou 5.x. Porta selecionada explicitamente. Consulte o manual antes de executar.

**Estado em 2026-12-16:** integrado à `main` do linux-toolbox e validado em bancada pelo PATH com esptool 4.14.0. Após entrada em download por software, a ferramenta executou o reset por watchdog e confirmou a reenumeração USB. Uma leitura 9P independente confirmou o retorno da aplicação. Compatibilidade com 5.x avaliada apenas em simulação.

**Limitações:** o sucesso da ferramenta não comprova o boot da aplicação. A verificação da porta não garante exclusividade. Outros chips, USB-OTG, adaptadores UART e Secure Download estão fora do escopo. Confira a instalação local.

**Referências:** [manual vigente](https://github.com/maujabur/linux-toolbox/blob/main/docs/esp-recover.md) e [implementação integrada](https://github.com/maujabur/linux-toolbox/blob/8d8099e428869f6082ee04d0bf4730cf14078d39/scripts/esp-recover.sh).

**Evidências:** [validação da ferramenta instalada](https://github.com/maujabur/embedded-9p/blob/2a540a9573d4175cb1daed2469b28939d1317797/coordination/reports/20261216-0511_codex_infra006-esp-recover.md) e [ensaios do comando esptool após entrada manual e por software](https://github.com/maujabur/embedded-9p/blob/95f7c95fb387914b7860115add7082e76e9a03a1/coordination/reports/20261216-0422_codex_m003j-watchdog.md).
