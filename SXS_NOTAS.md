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
- Manter histórico no padrão dos outros projetos (este arquivo + `CHANGELOG.md`).
- Dados da comunidade: usar como referência, com crédito, conferindo no jogo.

## Fila de pedidos
1. Base nova: abas, layout de celular e PT/EN.
2. Login e nuvem (o criador cria o projeto no Firebase e manda o `firebaseConfig`).
3. **Valores automáticos por nível**: escolhe o nível/estrela da skill e o app preenche % e fixo;
   edição manual continua possível.
4. Mostrar **quanto cada atributo aumenta o dano** (ex.: +1% de crítico, +1000 de ATK).
5. Relíquias especiais: marcar o que tem e somar os bônus.
6. Corrigir a calculadora (ver abaixo).

## Descobertas e dúvidas dos números
- **Fixo ÷ % é quase constante na mesma raridade e estrela** (calculado dos dados atuais):
  Lendária 2★ ≈ 12.100 (6 de 6 skills); Lendária 3★ ≈ 13.800 (6 de 7). Ou seja, sabendo o %, o
  fixo sai sozinho. Não se sabe ainda se a constante vem da estrela ou do nível da skill.
- **Fora do padrão, conferir no jogo:** Combo do Leão (15.788), Lâmina da Perdição (17.174) e
  Garra de Assura (1.203; fixo 481 parece faltar um dígito).
- Falta saber como o % cresce por nível/estrela.
- **Dano crítico:** o app trata 150% como bônus (crítico = 2,5×). Um guia da comunidade diz que o
  crítico padrão é 150% do dano normal (1,5×). Se for isso, o app infla o crítico. Conferir.
- O +60% do Símbolo → Impacto e o dano real do Desabamento não entram no total do setup.
- Maestria Física não entra no cálculo: falta saber a fórmula.

## Onde paramos (27/12/2026)
Projeto migrado do chat para o Claude Code. Histórico criado; o app ainda não mudou desde a v1.1.
