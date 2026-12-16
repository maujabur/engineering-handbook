# Infraestrutura

## Ferramentas de operação Linux e sessões remotas
**Busca:** tmux, SSH, agentes, sessões persistentes, supervisão, recuperação de sessão.

**Origem:** [linux-toolbox](https://github.com/maujabur/linux-toolbox). Consulte os utilitários e documentação existentes antes de criar novos scripts de operação. A restauração da estrutura de uma sessão não garante a restauração dos processos ou do trabalho.

## Permissões do codex-agente no Linux
**Busca:** Codex CLI, workspace-write, rede, on-request, approvals_reviewer, Git, SSH.

**Aplicabilidade:** [procedimento no linux-toolbox](https://github.com/maujabur/linux-toolbox/blob/main/docs/codex-agente.md) para projetos confiáveis com diretório próprio do codex-agente. Habilita rede no sandbox e encaminha pedidos de ampliação de permissões ao usuário. Políticas gerenciadas e opções da sessão podem prevalecer.

**Evidência em 2026-12-16:** [configuração e testes](https://github.com/maujabur/linux-toolbox/commit/b7f86657cabd53af754a0effe55637a4400ef59e). Quatro valores confirmados por config/read em processo isolado do Codex CLI 0.177.4.

## Ambientes ESP-IDF isolados
**Busca:** ESP-IDF, versões, esptool, Python, toolchain, build reproduzível.

**Prática:** manter versões de SDK e dependências isoladas; conferir ambiente ativo e ferramentas disponíveis antes de instalar ou compilar. Há experiência de bancada com ESP-IDF 5.5.6 e versões 6.x. Não presumir que um ambiente esteja instalado em determinada máquina. Consultar documentação do projeto e estado local.

## Contêineres Docker em servidores compartilhados com agentes
**Busca:** Docker, Compose, grupo docker, tmux, sg docker, sub-rede, portas, Tailscale, firewall.

**Prática:** projeto Compose próprio com sub-rede explícita fora de 172.17.0.0/16, portas publicadas só em loopback e na interface Tailscale, `restart: "no"` em experimentos e verificação de portas e sub-redes antes de subir. Quem entra no grupo `docker` só o obtém em sessões novas: um servidor tmux iniciado antes não o herda. Compare `id -Gn` do processo com `id -Gn <usuário>` e use `sg docker -c '...'` sem reiniciar sessões. O acesso ao grupo `docker` equivale a root; não o use para contornar permissões negadas. Firewall do host pode não ser inspecionável sem sudo; registre a limitação e teste as portas de fora do contêiner.

**Evidência em 2026-12-16:** laboratório Frigate (relatório local).

Este catálogo não contém credenciais, endereços privados, inventário de hosts ou autorização de acesso.
