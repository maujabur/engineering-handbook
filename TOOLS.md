# Ferramentas

## esp-recover — recuperação de ESP32-S3 preso em modo download
**Busca:** ESP32, ROM, boot, reset, watchdog, USB Serial/JTAG, esptool, gravação.

**Problema:** após entrada manual em download, o reset convencional pode deixar o chip na ROM. O reset explícito por watchdog recuperou a aplicação na bancada.

**Aplicabilidade:** Linux, ESP32-S3 com USB Serial/JTAG nativo, esptool 4.14.x ou 5.x. Porta selecionada explicitamente. Consulte o manual antes de executar.

**Estado em 2026-12-16:** procedimento demonstrado fisicamente com esptool 4.14.0; ferramenta publicada em branch, testes sem hardware e dry run reportados. Validação física do wrapper e integração definitiva ainda não confirmadas neste catálogo. Compatibilidade 5.x simulada.

**Limitações:** não comprova boot da aplicação, não garante exclusividade da porta, não implica suporte a outros chips. Verifique instalação local.

**Origem:** [linux-toolbox](https://github.com/maujabur/linux-toolbox). [Manual da versão inicial](https://github.com/maujabur/linux-toolbox/blob/8d8099e428869f6082ee04d0bf4730cf14078d39/docs/esp-recover.md). [Evidência experimental](https://github.com/maujabur/embedded-9p/blob/95f7c95fb387914b7860115add7082e76e9a03a1/coordination/reports/20261216-0422_codex_m003j-watchdog.md).
