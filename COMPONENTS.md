# Componentes e protocolos

## Launcher genérico de aplicações
**Busca:** launcher, inicialização, aplicações dedicadas, Linux, exemplos HTML, subtree.

**Finalidade:** reutilizar o mecanismo de lançamento de aplicações entre projetos, com contratos explícitos e exemplos de integração.

**Consumidores conhecidos:** Sky Rider e Laser-46, com versões diferentes.

**Estado em 2026-12-16:** extração para repositório independente em planejamento; Git subtree é a estratégia prevista. Contratos e estrutura ainda em definição. Não presumir compatibilidade entre versões.

**Origem:** [Sky Rider](https://github.com/maujabur/sky-rider). Atualizar com o repositório canônico após confirmação da extração.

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
