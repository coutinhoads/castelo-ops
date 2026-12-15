# AGENTS.md

Instruções de referência para gestores e assistentes de IA (incluindo Claude) que trabalharem neste repositório. Adaptar à rotina real da equipe.

## Antes de começar

1. Leia `README.md` e `CONTRIBUTING.md`.
2. Consulte `clientes/INDICE.md` para localizar o cliente e o gestor responsável.
3. Leia o `README.md` da pasta do cliente antes de alterar qualquer arquivo dela.

## Convenções

- Um cliente por pasta em `clientes/<nome-do-cliente>/`, criada a partir de `clientes/_template/`.
- Nomes de pastas e arquivos em minúsculas, sem acentos e com hífen no lugar de espaços.
- Datas no formato `AAAA-MM-DD` no início do nome de arquivos datados (reuniões, relatórios, registros).
- Relatórios consolidados ficam em `relatorios/`, separados da operação diária do cliente.

## Trabalho com IA

- A IA propõe; o gestor responsável revisa e aprova antes de valer.
- Registrar cada uso relevante em `clientes/<cliente>/registro-ia/`: data, objetivo, o que foi gerado e quem revisou.
- Não colar credenciais nem dados sensíveis em prompts nem em arquivos do repositório.
- Quando faltar informação, registrar a dúvida em `pendencias/` em vez de inventar.

## Ao concluir uma tarefa

- Atualizar `clientes/INDICE.md` se algo mudou (responsável, status, localidade).
- Deixar entregáveis em `entregaveis/` e pendências abertas em `pendencias/`.
- Descrever a alteração de forma curta e clara na mensagem de commit ou no pull request.
## Skills e mission-control

- Para tarefas recorrentes, seguir o padrão em [`skills/`](skills/README.md) (LP, criativo, vídeo/Reels, copy, tracking, relatório semanal, WhatsApp).
- Estado do cliente fica em `mission-control/` dentro da pasta do cliente (modelo em [`clientes/_template/mission-control/`](clientes/_template/mission-control/README.md)): atualizar estado, linha do tempo, NPS/satisfação, riscos, tratativas e próximo passo.
