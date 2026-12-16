# Skill `skilldoc` · Documentação de estudo de BI

Skill do Claude que monta um estudo de BI no padrão completo, com cinco entregáveis que usam os mesmos números:

1. Apresentação HTML (dashboard gerencial em telas, para reunião)
2. Excel com aba Dashboard, abas de resultado, base tratada, Regras_Descartes e Checagens
3. Documentação (Claude Doc e Word)
4. Script de validação em Python (`validar_<estudo>.py` + `.bat`), independente do código que montou o estudo
5. Apresentação mobile

As regras de qualidade aplicadas em todos: comparar par a par, descartes visíveis com quantidade e motivo, total coerente com as partes e todo número com a origem ao lado.

## Como usar

- **claude.ai:** compacte a pasta `skilldoc/` em um `.zip` e envie em *Configurações > Capacidades > Skills*.
- **Claude Code:** copie a pasta para `~/.claude/skills/skilldoc/`.

O conteúdo da skill está em [SKILL.md](SKILL.md). Nomes de clientes foram retirados, como no restante deste portfólio.
