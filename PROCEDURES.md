# Procedimentos

## Recuperação remota de ESP32-S3 após entrada manual em download
**Busca:** boot preso, ROM, reset manual, watchdog, esptool.

O reset por watchdog foi demonstrado em bancada como alternativa ao reset convencional após entrada manual em download. A retenção de straps é uma explicação compatível com as observações, não uma causa eletricamente demonstrada.

Use a ferramenta [esp-recover](TOOLS.md#esp-recover--recuperação-de-esp32-s3-preso-em-modo-download) conforme documentação e precondições. Confirme a aplicação por teste externo após o reset. Não extrapole a outros chips.

**Evidência:** [ensaios de 16/12/2026](https://github.com/maujabur/embedded-9p/blob/95f7c95fb387914b7860115add7082e76e9a03a1/coordination/reports/20261216-0422_codex_m003j-watchdog.md). [Documentação Espressif](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/troubleshooting.html).
