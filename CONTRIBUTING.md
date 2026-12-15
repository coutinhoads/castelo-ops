# Como contribuir

Referência simples para vários gestores trabalharem no mesmo repositório sem se atropelar. Ajustar conforme o tamanho da equipe.

## Fluxo sugerido

1. Crie uma branch a partir de `main`: `cliente/<nome>` para trabalho de um cliente, ou `docs/<assunto>` para estrutura geral.
2. Faça alterações pequenas e frequentes, com mensagens de commit curtas e claras.
3. Abra um pull request e peça revisão de outro membro — de preferência o gestor responsável pelo cliente.
4. Só faça merge depois da revisão aprovada.

## Regras de convivência

- Cada cliente tem um gestor responsável registrado em `clientes/INDICE.md`; alterações na pasta dele passam por essa pessoa.
- Não editar a pasta de outro cliente sem avisar o responsável.
- Conflitos de merge se resolvem conversando com quem fez a outra alteração, não sobrescrevendo.
- Novo cliente entra copiando `clientes/_template/` e atualizando o índice no mesmo pull request.
- Não registrar credenciais nem dados sensíveis; se algo assim entrar por engano, avisar a equipe na hora.

## Uso de IA nas contribuições

- Conteúdo gerado com IA é revisado por uma pessoa antes do merge.
- O uso fica registrado em `registro-ia/` na pasta do cliente (ver `AGENTS.md`).
## Skills e mission-control

- Padrões reutilizáveis ficam em [`skills/`](skills/README.md); ao melhorar um padrão, editar a skill correspondente em vez de criar cópia na pasta do cliente.
- Estado, linha do tempo, NPS/satisfação, riscos, tratativas e próximo passo ficam em `mission-control/` na pasta do cliente (modelo em [`clientes/_template/mission-control/`](clientes/_template/mission-control/README.md)).
