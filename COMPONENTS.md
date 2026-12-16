# Componentes e protocolos

## Launcher genérico de aplicações
**Busca:** launcher, inicialização, aplicações dedicadas, Linux, exemplos HTML, subtree.

**Finalidade:** reutilizar o mecanismo de lançamento de aplicações entre projetos, com contratos explícitos e exemplos de integração.

**Referência canônica:** [app-launcher e contratos](https://github.com/maujabur/app-launcher/blob/main/LEIA-ME.md) (acesso restrito). Distribuição local por Git subtree com versão e commit fixos. Configuração e scripts de entrada ficam no consumidor.

**Aplicabilidade:** sites estáticos offline em Linux e Windows, com modo palco opcional. [Sky Rider](https://github.com/maujabur/sky-rider/commit/f8f59a2a0a56073b475899ed40ccef1c9cdc609f) e [River Rider](https://github.com/maujabur/river-rider/commit/ba89d501b03e97ed21828040a2802b80dac0c32f) incorporaram v0.1.0 em main com o histórico de subtree preservado. Laser-46 mantém scripts próprios e exige adaptação do empacotamento e das opções de áudio.

**Estado em 2026-12-16:** [v0.1.0](https://github.com/maujabur/app-launcher/tree/v0.1.0), contratos em consolidação. HTTP local e Chrome headless verificados em Linux no exemplo e nos dois consumidores. Atualização por subtree validada. Windows e modo palco interativo ainda sem validação desta versão.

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
