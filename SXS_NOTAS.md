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
- **Dano crítico (resolvido 28/12):** é bônus. A tela do jogo mostra base 50% e total 78,3%, então o
  crítico bate 1,783×. A fórmula do app está certa; o **150% do exemplo é que estava errado** (corrigido
  na 1.6.0). Só muda o valor absoluto, não a ordem das skills.
- O +60% do Símbolo → Impacto e o dano real do Desabamento não entram no total do setup.
- Maestria Física "aumenta o dano físico causado"; a Elemental, o dano elemental (texto do jogo, via
  gacha.gg). Falta a fórmula, por isso não entram no cálculo.

## Plano combinado (28/12/2026)
- **1.6.0 Perfil (feito 28/12):** janela de classe + janela de atributos (gerais e detalhes por fonte). Os atributos
  saem da Calculadora, que mostra só um resumo.
- **1.7.0 Coleção de técnicas e amuletos** em gavetas: todos na tela, claro = tem, escuro = não tem,
  clicar alterna. Apagar guarda os números. Setup só mostra o que a pessoa tem.
  Ficha: nome, tipo, nível, estrelas, o que faz (etiquetas), recarga, dano, descrição, desenho do efeito.
- **1.8.0 Relíquias** no mesmo esquema; ter já conta, display dá +20%.
- O geral do jogo **é a soma das fontes** (conferido): a conta usa o geral, os detalhes só explicam.
- Atributo sem fórmula conhecida é guardado, mas o app avisa que não entra na conta.

### Classes (gacha.gg)
- Guerreiro → **Duelista** → Berserker → Conqueror → Ravager → Marauder → Doomreaver
- Guerreiro → **Cavaleiro** → Paladin → Guardian → Templar → Justicar → Vindicator
- Mago → **Feiticeiro** (Sorcerer) → Archmage → Destroyer → Magister → Arcanarch → Thaumaturge
- Mago → **Sábio** (Sage) → Arcanist → Dominator → Prophet → Hierarch → Demiurge

### Atributos do criador, nível 85 (ditados em 28/12)
| Fonte | ATK | DEF | HP | VEL | Outros |
|---|---|---|---|---|---|
| **Geral** | 48,4k | 37,4k | 179k | 33,4k | crít 22%, dano crít 78,3%, res crít 10%, bloqueio 11,9%, efic. bloqueio 100%, precisão 3,86%, aum. dano 10,9%, res dano 3,55%, cura 0%, PvE +4%, res PvE 4%, acerto efeito 0%, res efeito 399, maestria elem. 5,49k, res elem. 9,5k, maestria fís. 688, res fís. 2,69k |
| Personagem | 5,83k | 5,83k | 29,1k | 4,66k | dano crít 50%, efic. bloqueio 100% |
| Classe | 2,45k | 2,09k | 11,5k | 1,89k | crít 15% |
| Companheiro | 5,75k | 4,58k | 22,5k | 3,54k | aum. dano 4%, res dano 3% |
| Equipamento | 15,6k | 12,9k | 46,7k | 12,5k | crít 4,65%, dano crít 19,3%, res crít 7,65%, bloqueio 11,9%, precisão 3,86%, maestria elem. 5,04k, res elem. 8,9k, maestria fís. 688, res fís. 2,42k |
| Relíquia | 9,01k | 3,79k | 23,4k | 4,45k | res efeito 399, dano crít 9%, aum. dano 5,8%, maestria elem. 448, res elem. 598, res fís. 268, afinidades e égides |
| Prato | 723 | 477 | 5,12k | 318 | |
| Mapa | 1,39k | 250 | 7,15k | 310 | crít 2,4%, res crít 2,4%, PvE +3%, res PvE 3% |
| Phantom | 7,22k | 7,23k | 34,1k | 5,61k | aum. dano 1,1%, res dano 0,55% |
| Guilda | 217 | | | | |
| Visual | 217 | 204 | 1,02k | 115 | PvE +1%, res PvE 1% |

- Afinidades: vento 1,44k · água 889 · fogo 1,5k · luz 2,49k · trevas 1,37k.
- Égides: vento 1,02k · água 786 · fogo 1,04k · luz 1,27k · trevas 854.
- O HP das fontes soma 180,6k e a tela mostra 179k: conferido no jogo, é isso mesmo (0,9% de diferença).
- **Atenção:** o equipamento tem 5,04k de maestria elemental e só 688 de física, o contrário do que a
  build física pede.

## Fontes (acesso liberado no ambiente `sxs-stats`)
- Relíquias especiais: planilha do QY Maple, aba "Relic Special Stats" (gid 1227676989). Dá pra ler
  inteira pela URL `pubhtml/sheet?headers=false&gid=…` (link no HTML do repo dele). A planilha não
  diz a unidade dos valores.
- `prydwen.gg/sword-x-staff/skills`: 376 skills com nome em inglês, descrição e recarga, **sem** valores.
- `gacha.gg/sword-x-staff`: atributos, classes e custos de evolução. Sem fórmula de dano.
- `zeroluck.gg`: fechou.

## Onde paramos (27/12/2026)
v1.3.0 (login) juntada na `main` pelo PR 1. v1.4.0 (aviso de atualização, pedido do criador, igual
ao GatoLand e ao Ônibus) , v1.4.1 (começo
vazio, Upload, Download, "Como usar"), v1.5.0 (Sobre) e v1.6.0 (Perfil) no PR 2, esperando o merge.
As contas não mudaram: os totais dos setups são iguais aos da v1.1.
Projeto Firebase `sxs-stats` criado (plano Spark, sem Analytics e sem Gemini). Domínio
`mmbrosium.github.io` autorizado, Firestore criado e regras publicadas (27/12). Provedor
Google ativado. **Falta confirmar:** login real no site publicado. Sincronização e regras testadas no emulador; a janela
de login do Google só dá pra testar no site publicado.
Próximo: valores por nível (esperando prints) e relíquias.
