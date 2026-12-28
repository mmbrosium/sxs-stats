# SxS Stats — contexto do projeto

Ferramenta web (página única, sem build) que calcula dano e monta builds para o jogo
**Sword x Staff**. Serve ao personagem do Paulo (`mmbrosium`): classe **Berserk**
(caminho Guerreiro → Duelista → Berserker), por volta do **nível 82**.

Nasceu de "resenhas" (sessões de análise) em que o Paulo narra os números do jogo e a
gente converte em build ótima. A ferramenta é a versão viva disso — tipo planilha: edita
o número, o DPS recalcula na hora.

## Arquivos
- `index.html` — o app inteiro (HTML + CSS + JS vanilla; a única dependência é o SDK do Firebase, via CDN).
- `firestore.rules` — regras do banco. Mudou aqui, tem que publicar no painel do Firebase.
- `README.md` — descrição pública.
- `CHANGELOG.md` — histórico de versões (atualizar a cada versão).
- `SXS_NOTAS.md` — decisões, onde paramos e fila de pedidos. **Ler no começo e atualizar ao fim
  de cada bloco de trabalho.**

Site estático. Roda abrindo o `index.html`. Publicado via GitHub Pages em
`mmbrosium.github.io/sxs-stats`.

## Modelo de dados (dentro do `index.html`, const `DEFAULT_SKILLS`)
O app **começa vazio** (`vazio()`). `DEFAULT_SKILLS`, `EXEMPLO_STATS` e os picks de `SETUPS` formam o
"Carregar exemplo" (`exemplo()`); `DEFAULT_SKILLS` também é o catálogo da janela de nova skill.
Cada skill tem: `name, rarity, element, pct, flat, hits, cd, target, tag`.
- `pct` = fração do ATK **por uso** (já somada quando a skill tem múltiplos hits).
- `flat` = valor fixo **por uso** (idem).
- `cd` = recarga em turnos (`0` = sem recarga, dispara todo turno).
- `element` = `phys | fogo | vento | trevas | agua | luz | buff`.
- `tag` com prefixo `amp:` marca skills de amplificação/utilidade (viram ▲ verde e entram nos avisos).

## Estrutura do app
- **Arquivo e nuvem usam o mesmo formato** (`normal()`, `FORMATO`, `migra()`): o passo a passo pra
  guardar um dado novo está no comentário acima do `FORMATO`. Arquivo antigo tem que sempre abrir.
- **Perfil** (`perfil`): `cls` (caminho em `CLASSES`), `lvl`, os atributos de `ATTRS` e `det` (por fonte, `FONTES`).
  Fica todo dentro de `stats`, que o `firestore.rules` limita a 40 campos. `NA_CONTA` = os que entram no dano.
  O geral já é a soma das fontes: nunca somar os dois.
- **Abas** por hash (`#perfil`, `#calc`, `#setups`, `#ajuda`, `#sobre`): bloco `data-tab` + link no `<nav>`.
- **Idiomas:** `TXT.pt` e `TXT.en` com as mesmas chaves; `t("chave")` no JS, `data-i18n` no HTML.
  Texto novo entra sempre nos dois.
- **Skills são salvas em português** (o nome é o que liga a skill ao setup). `SKILLS_EN` só traduz
  o que aparece na tela. Skill nova em `DEFAULT_SKILLS` precisa de entrada em `SKILLS_EN`.
- **Mudou o que o site coleta, guarda ou carrega de fora?** Atualiza `priv` nos dois idiomas, com a data.
- Texto que vem do usuário ou de arquivo passa por `esc()` antes de ir pro HTML.
- Até 820px a tabela vira cartões (só CSS). Versão: `VERSAO` no `index.html` + `CHANGELOG.md`.
- **Suba a `VERSAO` em toda mudança que vai pro site** (regra do `x.y.z` no `SXS_NOTAS.md`): é ela que dispara o aviso
  "Nova atualização disponível!" (`checaVersao()`) pra quem está com a versão antiga.

## Fórmulas (fonte da verdade do cálculo)
- `critMult = 1 + (critRate/100) × (critDmg/100)` — o Dano Crítico da tela do jogo já é o bônus (base 50%)
- `danoPorUso = (pct × ATK + flat) × critMult`
- `danoPorTurno = danoPorUso / (cd + 1)`  ← proxy de frequência de disparo
- Totais de setup = soma do `danoPorTurno` dos 4 slots (comparativo, não DPS absoluto).

## Mecânicas do jogo já apuradas (não reaprender do zero)
- **Build é física pura.** Prioridade de substat: **Maestria Física > ATK > SPD** (arma/manopla/botas).
  Maestria Elemental é substat a EVITAR. Logo **afinidade elemental ≈ irrelevante** pra esse
  personagem — por isso skills elementais (fogo/vento/trevas) são preteridas, mesmo com % alta.
- **Combo de boss:** `Símbolo Fragmentador` (+60% dano na próxima técnica, prioriza alvo grande)
  → `Impacto Pesado` (nuke de 166k/uso). O app acende "✓ Combo ativo" quando os dois estão juntos.
- **Quebra de armadura (-30% DEF) não acumula** — só a de maior nível vale, então 1 skill basta.
  Candidatas: `Ataque em Salto` (física, preferida) ou `Lâmina da Perdição` (trevas, 0★).
- **Impacto Pesado** é a maior fonte de dano single-target, disparado (mítico). Nunca bancar.
- **Combo do Leão** mira alvo ALEATÓRIO próximo — ruim com minions. `Investida Relâmpago`
  (mítica, sem recarga) bate ele em dano e confiabilidade.
- **Relíquias (a implementar):** todos os atributos já ficam ativos só por possuir a relíquia;
  pôr no display dá **+20%** nos atributos daquela relíquia. Só vale display em relíquia de
  linha **Afinidade** (dano) — linha **Égide** = resistência, inútil pra DPS. Como a build é
  física, as de **Ataque** ganham das de afinidade pura (ex: Tabuleta Ancestral fica no banco).

## Os 3 setups (const `SETUPS`)
- **🎯 Boss/Raid:** Símbolo Fragmentador · Impacto Pesado · Investida Relâmpago · Desabamento da Montanha.
- **🍚 Padrão (coringa):** Espada Pôr do Sol · Investida Relâmpago · Impacto Pesado · Ataque em Salto.
- **🧹 Área/Limpeza:** Espada Pôr do Sol · Golpe Giratório · Corte Quadrante · Investida Relâmpago.

## Estado atual e roadmap
- **Persistência:** `localStorage` sempre; com login Google, também no Firestore em `users/{uid}`
  (`{v, rev, stats, skills, picks, updatedAt}`). `sxs_sync = {uid, rev, dirty}` diz de qual conta e
  versão são os dados locais. `mexeu()` marca edição, `confere()` decide enviar, baixar ou perguntar,
  `envia()` usa transação pra não sobrescrever versão mais nova. Campo novo no documento precisa
  entrar em `normal()` e no `firestore.rules`.
- **A fazer:** aba de **relíquias** (vitrine por elemento), **amuletos/charms** nos 3 setups
  (faltam números: Choque Flamejante, Turbina de Lâminas, Maestria de Ataque + taxa de crítico real).

## Convenções
- App em **pt-BR e inglês**; commits e notas em pt-BR, tom direto e informal. Sem framework, sem passo de build.
- Ao mexer no `index.html`, manter o estilo: dark, compacto, tabela editável, sem libs externas (fora o Firebase).
