# Componentes e protocolos

## Launcher genérico de aplicações
**Busca:** launcher, inicialização, aplicações dedicadas, Linux, exemplos HTML, subtree.

**Finalidade:** reutilizar o mecanismo de lançamento de aplicações entre projetos, com contratos explícitos e exemplos de integração.

**Referência canônica:** [app-launcher e contratos](https://github.com/maujabur/app-launcher/blob/main/LEIA-ME.md) (acesso restrito). Distribuição local por Git subtree com versão e commit fixos. Configuração e scripts de entrada ficam no consumidor.

**Aplicabilidade:** sites estáticos offline em Linux e Windows, com modo palco opcional. [Sky Rider](https://github.com/maujabur/sky-rider/commit/e6c5fa183a50ce26ed99e04bbf1ca54310584007) e [River Rider](https://github.com/maujabur/river-rider/commit/451732f13d622ad540525578ec2c83412ea1cd73) incorporaram v0.2.0 via subtree. Ao migrar de v0.1.0, atualize os adaptadores conforme a documentação canônica. Laser-46 mantém scripts próprios.

**Estado em 2026-12-16:** [v0.2.0](https://github.com/maujabur/app-launcher/tree/v0.2.0) com diagnóstico independente por clone ou ZIP. HTTP local, persistência, políticas de autoplay e integração verificados em Linux com Chrome headless. [Validação física e regressão de autoplay](https://github.com/maujabur/app-launcher/blob/1e3175ee6bae3dcbd1b5082cf57a4a3c1626542c/docs/autoplay.md). O operador confirmou inicialização normal e modo palco pelo pendrive em Linux e Windows. Autoplay com yes verificado no Chrome em Linux, pendente no equipamento físico.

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
