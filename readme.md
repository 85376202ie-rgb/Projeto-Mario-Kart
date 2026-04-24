<h1>Desafio de projeto do Felipão: Skullgirls.JS</h1>

  <table>
        <tr>
            <td>
                <img src="./docs/joguin.png" alt=" Skullgirls" width="200">
            </td>
            <td>
                <b>Objetivo:</b>
                <p>Skullgirls é um jogo de luta 2D rápido e técnico, lançado originalmente em 2012, conhecido por seu estilo visual desenhado à mão (Dark Deco) e jogabilidade competitiva baseada em equipes. Situado em um mundo de fantasia sombria, os jogadores controlam personagens (principalmente femininos) que lutam pelo artefato "Skull Heart". </p>
            </td>
        </tr>
    </table>

<h2>Players</h2>
      <table style="border-collapse: collapse; width: 800px; margin: 0 auto;">
        <tr>
            <td style="border: 1px solid black; text-align: center;">
                <p>Filia Sprite</p>
                <img src="./docs/joguinho 1.gif" alt="Skullgirls" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Ataque: 4</p>
                <p>Poder: 5</p>
                <p>Defesa: 4</p>
            </td>
             <td style="border: 1px solid black; text-align: center;">
                <p>Double</p>
                <img src="./docs/joguinho2.gif" alt="Skullgirls" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Ataque: 3</p>
                <p>Poder: 4</p>
                <p>Defesa: 2</p>
            </td>
              <td style="border: 1px solid black; text-align: center;">
                <p>Parasoul</p>
                <img src="./docs/joguinho 3.gif" alt="Skullgirls" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Ataque: 4</p>
                <p>Poder: 3</p>
                <p>Defesa: 2</p>
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; text-align: center;">
                <p>Black Dahlia</p>
                <img src="./docs/joguinho 4.gif" alt="Skullgirls" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Ataque: 5</p>
                <p>Poder: 4</p>
                <p>Defesa: 4</p>
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Eliza</p>
                <img src="./docs/joguinho 5.gif" alt="Skullgirls" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Ataque: 5</p>
                <p>Poder: 4</p>
                <p>Defesa: 5</p>
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Peacock</p>
                <img src="./docs/joguinho 6.gif" alt="Skullgirls" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Ataque: 4</p>
                <p>Poder: 2</p>
                <p>Defesa: 3</p>
            </td>
        </tr>
    </table>

<p></p>

<h3>🕹️ Regras & mecânicas:</h3>

<b>Jogadores:</b>

<input type="checkbox" id="jogadores-item" />
<label for="jogadores-item">O Computador deve receber dois personagens para disputar a luta em um objeto cada</label>

<b>Pistas:</b>

<ul>
  <li><input type="checkbox" id="pistas-1-item" /> <label for="pistas-1-item">Os personagens irão lutar em um campo aleatório de 5 rodadas</label></li>
  <li><input type="checkbox" id="pistas-2-item" /> <label for="pistas-2-item">A cada rodada, será sorteado um bloco da campo que pode ser um ataque, defesa ou confronto final</label>
    <ul>
      <li><input type="checkbox" id="pistas-2-1-item" /> <label for="pistas-2-1-item">Caso o bloco do combate seja um ataque, o jogador deve jogar um dado de 6 lados e somar o atributo ATAQUE, quem vencer ganha um ponto</label></li>
      <li><input type="checkbox" id="pistas-2-2-item" /> <label for="pistas-2-2-item">Caso o bloco da defesa seja uma DEFESA, o jogador deve jogar um dado de 6 lados e somar o atributo DEFESA, quem vencer ganha um ponto</label></li>
      <li><input type="checkbox" id="pistas-2-3-item" /> <label for="pistas-2-3-item">Caso o bloco da pista seja um CONFRONTO, o jogador deve jogar um dado de 6 lados e somar o atributo PODER, quem perder, perde um ponto</label></li>
      <li><input type="checkbox" id="pistas-2-3-item" /> <label for="pistas-2-3-item">Nenhum jogador pode ter pontuação negativa (valores abaixo de 0)</label></li>
    </ul>
  </li>
</ul>

<b>Condição de vitória:</b>

<input type="checkbox" id="vitoria-item" />
<label for="vitoria-item">Ao final, vence quem acumulou mais pontos</label>