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
