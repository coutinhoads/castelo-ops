# castelo-ops

Referência estrutural de repositório para uma agência com vários gestores trabalhando com apoio de IA.

## Estrutura proposta

```text
.
├── README.md                  # este arquivo
├── AGENTS.md                  # instruções para IA e gestores
├── CLAUDE.md                  # ponteiro para AGENTS.md
├── CONTRIBUTING.md            # como os membros contribuem
├── clientes/
│   ├── INDICE.md              # lista de clientes e responsáveis
│   ├── _template/             # modelo enxuto para novo cliente
│   └── exemplo-generico/      # exemplo fictício preenchido
└── relatorios/                # relatórios consolidados, separados por cliente
```

## Como começar

1. Copie `clientes/_template/` para `clientes/<nome-do-cliente>/`.
2. Preencha o `README.md` da pasta com os campos indicados.
3. Registre o cliente em `clientes/INDICE.md`.
4. Use as subpastas do template conforme a rotina da equipe.

## Princípios

- Uma pasta por cliente; nada de cliente real neste modelo.
- Informação operacional fica junto do cliente; relatórios consolidados ficam em `relatorios/`.
- Não registrar credenciais nem dados sensíveis no repositório.
- Toda alteração relevante passa por revisão de outra pessoa da equipe (ver `CONTRIBUTING.md`).
- Uso de IA é registrado em `registro-ia/` dentro da pasta do cliente.

## Skills e mission-control

- [`skills/`](skills/README.md) — catálogo de padrões curtos (LP, criativo, vídeo/Reels, copy, tracking, relatório semanal e WhatsApp).
- [`clientes/_template/mission-control/`](clientes/_template/mission-control/README.md) — estado, linha do tempo, NPS/satisfação, riscos, tratativas e próximo passo de cada cliente.
