# Princípios de engenharia

A fonte canônica é [engineering-principles](https://github.com/maujabur/engineering-principles). Consulte os princípios relevantes à decisão, incluindo as referências de UX quando aplicáveis.

Para o handbook, são particularmente relevantes a reutilização de ferramentas, manutenção, evidência experimental, distinção entre execução e autoridade e atenção humana como recurso finito. Não duplique a redação normativa aqui.

O rigor deve ser proporcional ao risco e à reversibilidade. Conhecimento reutilizável deve sobreviver à troca de projetos e agentes, sem gerar documentação desproporcional ao benefício.

## Interfaces de comando compactas (Compact Command Interfaces)

**Busca:** CLI, console serial, monitor embarcado, instrumentos de bancada, mnemônicos, diagnóstico.

Para interfaces técnicas de operação manual frequente, preferir mnemônicos inequívocos de duas ou três letras, com consultas, ajuda, unidades e respostas previsíveis. Convenção de projeto, não requisito universal nem substituto de controles de segurança.

**Referência canônica:** [UX/UI Principles — Compact command interfaces for frequent manual operation](https://github.com/maujabur/engineering-principles/blob/main/ux/PRINCIPLES.md#9-compact-command-interfaces-for-frequent-manual-operation). **Estado:** preferência de projeto registrada em 16/12/2026; aplicabilidade e validação dependem do instrumento.

## Disponibilidade funcional na linguagem do usuário

**Busca:** UX, microcopy, estado offline, disponibilidade, prontidão, indicadores de estado.

**Referência canônica:** [UX/UI Principles — Communicate functional availability in user terms](https://github.com/maujabur/engineering-principles/blob/main/ux/PRINCIPLES.md#10-communicate-functional-availability-in-user-terms). **Estado:** princípio registrado em 27/12/2026 após relato de ambiguidade no Série Rider; [ajuste de texto publicado](https://github.com/maujabur/series-rider/commit/46a23789a0d8e55de96a4518de5a48f546fbb6b1), ainda sem validação humana da nova redação. Relacionado a P003 (dimensões da disponibilidade).
