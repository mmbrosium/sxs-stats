# Changelog — SxS Stats

Formato baseado em "Keep a Changelog".

## [1.2.0] — 2026-12-27
### Adicionado
- **Abas**: Calculadora, Setups e Dados. No celular elas ficam embaixo, na altura do dedão.
- **Português e inglês**: botão PT/EN no topo; na primeira visita segue o idioma do navegador.
  Nomes das skills em inglês são os oficiais (fonte: Prydwen).
- **Layout de celular**: cada skill vira um cartão, com menu pra escolher a ordem.
- Aviso na tela do que ainda não entra na conta (Maestria, combo e dano real do Desabamento).
- `CHANGELOG.md` (histórico de versões) e `SXS_NOTAS.md` (decisões, onde paramos e fila de
  pedidos), no mesmo padrão dos outros projetos.

### Corrigido
- Renomear uma skill não tira mais ela dos setups. Nome repetido ou vazio é recusado.
- Campo numérico apagado vira 0 em vez de quebrar a conta.
- Arquivo importado é conferido antes de entrar.

## [1.1.0] — 2026-12-27
### Adicionado
- `CLAUDE.md` com o contexto do projeto.
- Exportar e importar os dados em JSON.
- Atributos e setups também ficam salvos no navegador (`localStorage`).

## [1.0.0] — 2026-12-27
### Adicionado
- Calculadora de dano com tabela de técnicas editável e atributos do personagem.
- 3 setups (Boss, Padrão, Área) com total por turno e avisos automáticos.
