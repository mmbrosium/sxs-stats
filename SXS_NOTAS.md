# SxS Stats — anotações para continuar o trabalho

Ponto de partida para uma sessão nova do Claude (ou qualquer pessoa) continuar o projeto sem
perder o fio da conversa.

## Regras deste arquivo (para o Claude)
1. **Leia este arquivo e o `CLAUDE.md` antes de qualquer coisa.**
2. **Atualize ao fim de cada bloco de trabalho**: "Onde paramos", "Fila de pedidos" e "Combinado".
   Faça commit junto com o trabalho.
3. Datas no formato DD/MM/AAAA.
4. **Este arquivo é público.** Nada de e-mail, senha, chave ou dado pessoal.
5. `CLAUDE.md` = arquitetura e mecânicas. `CHANGELOG.md` = versões. Este = conversa, decisões e fila.

## Visão do criador (27/12/2026)
Um guia da comunidade de Sword x Staff **com calculadora junto**, mais bonito e fácil de usar que o
guia atual (`qymaple.github.io/sxs-research-global`, que é planilha embutida e tem menu que
estoura a tela). Tem que funcionar bem no celular.

## Combinado com o criador (não mudar sem perguntar)
- Tudo neste repositório mesmo.
- **Dados na nuvem com login**, para PC e celular mostrarem a mesma coisa. Só `localStorage` não serve.
- Caminho proposto e aceito: **login com Google via Firebase** (Auth + Firestore). Sem login, continua salvando no
  navegador. ID do jogo, se entrar, é campo do perfil, não serve de login.
- **PT e EN**: português é a língua em que ele joga; inglês é a principal da comunidade.
- **Versão x.y.z** (27/12): **x** = mudança grande, o app muda de cara; **y** = mudança pequena;
  **z** = microajuste, visual ou hotfix, normalmente até 10, podendo ir até 99. Não inflar número.
- **Upload e Download em JSON fixos no topo**, nesta e nas próximas versões.
- **Quem abre do zero encontra tudo vazio** e o "Como usar" (decidido em 27/12). Exemplo só se a
  pessoa clicar em "Carregar exemplo".
- Manter histórico no padrão dos outros projetos (este arquivo + `CHANGELOG.md`).
- Dados da comunidade: usar como referência, com crédito, conferindo no jogo.

## Fila de pedidos
1. ~~Base nova: abas, layout de celular e PT/EN.~~ Feito na v1.2.0.
2. Login e nuvem: código pronto na v1.3.0. Falta o criador ativar no painel (ver "Onde paramos").
3. **Valores automáticos por nível**: escolhe o nível/estrela da skill e o app preenche % e fixo;
   edição manual continua possível.
4. Mostrar **quanto cada atributo aumenta o dano** (ex.: +1% de crítico, +1000 de ATK).
5. Relíquias especiais: marcar o que tem e somar os bônus.
6. Corrigir a calculadora (ver abaixo).

## Descobertas e dúvidas dos números
- **Como a skill cresce** (wiki no Fandom, páginas "Skill Overview" e "Skill Ascend"; aproximado):
  - **nível** sobe só o fixo; **estrela** sobe só o fixo (~15% cada);
  - **qualidade** (Rara → Épica → Lendária → Mítica → Divina → Imortal) sobe % e fixo
    (~25% em técnica, ~20% em charm).
- **Bate com os nossos dados:** fixo ÷ % é quase constante na mesma qualidade e estrela.
  Lendária 1★ 10.385 (1 skill) · 2★ ≈ 12.100 (6 de 6) · 3★ ≈ 13.800 (6 de 7), ou seja, +17% e +14%
  por estrela. Mítica 0★ 12.911 · 1★ 14.769 (+14%), 1 skill cada.
- **Fora do padrão, conferir no jogo:** Combo do Leão (15.788), Lâmina da Perdição (17.174),
  Garra de Assura (1.203; fixo 481 parece faltar um dígito) e Investida Relâmpago (marcada como
  Mítico máx, mas com proporção de Mítico 0★). Pode ser só nível de skill diferente.
- **Golpe de Fogo (Fire Slash):** está como alvo único; o Prydwen diz área 3×2. Puxão Gravitacional
  está com recarga 1; no Prydwen aparece sem recarga. Conferir no jogo.
- **Falta:** quanto o fixo sobe por **nível**. Nenhuma fonte lida traz o número; precisa de prints
  da mesma skill em níveis diferentes.
- **Dano crítico:** o app trata 150% como bônus (crítico = 2,5×). Um guia da comunidade diz que o
  crítico padrão é 150% do dano normal (1,5×). Se for isso, o app infla o crítico. Conferir.
- O +60% do Símbolo → Impacto e o dano real do Desabamento não entram no total do setup.
- Maestria Física não entra no cálculo: falta saber a fórmula.

## Fontes (acesso liberado no ambiente `sxs-stats`)
- Relíquias especiais: planilha do QY Maple, aba "Relic Special Stats" (gid 1227676989). Dá pra ler
  inteira pela URL `pubhtml/sheet?headers=false&gid=…` (link no HTML do repo dele). A planilha não
  diz a unidade dos valores.
- `prydwen.gg/sword-x-staff/skills`: 376 skills com nome em inglês, descrição e recarga, **sem** valores.
- `gacha.gg/sword-x-staff`: atributos, classes e custos de evolução. Sem fórmula de dano.
- `zeroluck.gg`: fechou.

## Onde paramos (27/12/2026)
v1.3.0 (login) juntada na `main` pelo PR 1. v1.4.0 (aviso de atualização, pedido do criador, igual
ao GatoLand e ao Ônibus) e v1.4.1 (Upload, Download e
"Como usar") no branch `claude/epic-johnson-swkn5d`, fora do site.
As contas não mudaram: os totais dos setups são iguais aos da v1.1.
Projeto Firebase `sxs-stats` criado (plano Spark, sem Analytics e sem Gemini). Domínio
`mmbrosium.github.io` autorizado, Firestore criado e regras publicadas (27/12). Provedor
Google ativado. **Falta confirmar:** login real no site publicado. Sincronização e regras testadas no emulador; a janela
de login do Google só dá pra testar no site publicado.
Próximo: valores por nível (esperando prints) e relíquias.
