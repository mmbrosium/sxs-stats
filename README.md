# SxS Stats

Calculadora de dano e montador de build para **Sword x Staff** (classe Berserk, caminho Duelista).

É um app de página única — tipo planilha viva: edita os números das skills e dos atributos e o DPS recalcula na hora. Tudo fica salvo no navegador e, se você entrar com Google, também na tua conta, pra ver no PC e no celular.

## O que faz
- **Português e inglês**, com layout próprio pra celular.
- **Atributos** editáveis (Ataque, Taxa/Dano de crítico, Maestria, Nível). O multiplicador médio de crítico é aplicado no dano — dá pra simular a Fúria Sangrenta (+40% crit) só subindo a taxa.
- **Tabela de técnicas** com `% por uso`, `fixo por uso`, `recarga`, elemento, alvo. Calcula:
  - **Dano/uso** = `% × Ataque + fixo` × multiplicador de crítico
  - **Dano/turno** = dano/uso ÷ (recarga + 1) — proxy de frequência de disparo
  - Ordenável por qualquer coluna; filtro por elemento; adicionar/editar/restaurar skills.
- **3 setups** (Boss, Padrão coringa, Área) com 4 slots cada, total somado e avisos automáticos:
  - combo Símbolo → Impacto Pesado, redundância de quebra de armadura, skills elementais, alvo aleatório do Combo do Leão.

## Dados
Base: resenha de 27/12/2026, personagem nível 82, ATK 44.000. Fórmula: dano = `% do ATK + valor fixo`, somado quando a skill tem múltiplos hits.

## Rodar
Abre o `index.html` no navegador. Sem build. O login (Firebase) só funciona no site publicado; o resto roda local.

## A fazer
- Valores automáticos por nível da skill
- Aba de relíquias e amuletos/charms
