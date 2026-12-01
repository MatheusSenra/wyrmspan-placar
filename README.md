<div align="center">

<img src="assets/icons/icon-192.png" width="88" alt="">

# Placar Wyrmspan

**A ficha de pontuação do bloquinho de Wyrmspan, agora no celular.**<br>
Preencha, some e descubra quem venceu, sem lápis e sem conta de cabeça.

[![Abrir o placar](https://img.shields.io/badge/▶_Abrir_o_placar-528790?style=for-the-badge)](https://matheussenra.github.io/wyrmspan-placar/)

![Arquivo único](https://img.shields.io/badge/arquivo_único-index.html-3f6e76?style=flat-square)
![Sem dependências](https://img.shields.io/badge/dependências-nenhuma-3f6e76?style=flat-square)
![Funciona offline](https://img.shields.io/badge/salva_no-navegador-3f6e76?style=flat-square)
![PT | EN](https://img.shields.io/badge/idiomas-PT_%7C_EN-3f6e76?style=flat-square)
[![Licença MIT](https://img.shields.io/badge/licença-MIT-3f6e76?style=flat-square)](LICENSE)

<br>

<img src="assets/demo.gif" alt="Demonstração: os pontos de quatro jogadores sendo preenchidos linha a linha até o vencedor ser destacado" width="820">

</div>

---

## O que ele faz

|   |   |
|---|---|
| 🧮 **Soma em tempo real** | O total de cada jogador atualiza a cada número digitado. |
| 🪙 **Moedas e itens separados** | Digite moedas e itens (tinturas, cartas de escama, cristais) e ele calcula `1 por moeda + ⌊itens ÷ 4⌋`. |
| 👑 **Vencedor automático** | A coluna com mais pontos ganha destaque. Em caso de empate, vence quem tem **mais Dragões no Tabuleiro Individual**. |
| 👥 **1 a 5 jogadores** | Mostre só as colunas que a partida precisa. |
| 💾 **Salva sozinho** | Tudo fica guardado no navegador. Fechou a aba sem querer? Os pontos continuam lá. |
| 🌐 **Português e inglês** | Um toque alterna o idioma. Os textos seguem o bloco oficial de cada idioma. |
| 📱 **Feito para o celular** | Teclado numérico, coluna de categorias fixa ao rolar e **Enter** pula para a próxima linha do mesmo jogador. |

## Categorias de pontuação

A página segue a ordem da ficha impressa:

| | Categoria | Como conta |
|:-:|---|---|
| 🏛️ | Marcadores na Guilda do Dragão | pontos da trilha |
| <img src="assets/icon.png" width="20"> | Impressos nos dragões | valor de cada carta |
| <img src="assets/icon.png" width="20"> | Habilidades de fim de partida | soma das habilidades com bandeira |
| 🥚 | Ovos | 1 por ovo\* |
| 🍖 | Recursos estocados | 1 por recurso\* |
| 🃏 | Cartas inseridas | 1 por carta\* |
| 🎯 | Objetivos públicos | empates amigáveis (p. 15 do manual) |
| 🪙 | Moedas & itens restantes | 1 por moeda + 1 a cada 4 itens, arredondado para baixo |

<sub>\* exceto se for indicado o contrário na carta.</sub>

## Capturas de tela

<table>
  <tr>
    <th>Computador</th>
    <th>Celular</th>
  </tr>
  <tr>
    <td><img src="assets/screenshot-desktop.png" alt="Placar no computador com quatro jogadores" width="560"></td>
    <td><img src="assets/screenshot-mobile.png" alt="Placar no celular, com a coluna de categorias fixa" width="240"></td>
  </tr>
</table>

## Como usar

1. Abra **[matheussenra.github.io/wyrmspan-placar](https://matheussenra.github.io/wyrmspan-placar/)** no celular ou no computador.
2. Escolha o número de jogadores e escreva os nomes.
3. Preencha cada linha. O total e o vencedor aparecem na hora.
4. Ao terminar, toque em **Nova partida** duas vezes para limpar os pontos. Os nomes ficam.

> [!TIP]
> No celular, use **Adicionar à tela de início** no menu do navegador. O placar abre como um app.

## Hospede a sua cópia

O placar inteiro é um único arquivo, [`index.html`](index.html), com estilos, código e ícones embutidos. Para ter o seu:

- **Abrir direto:** baixe o `index.html` e abra no navegador.
- **GitHub Pages:** faça um fork, vá em *Settings → Pages* e publique a branch `main`.
- **Netlify Drop:** arraste o arquivo para [app.netlify.com/drop](https://app.netlify.com/drop).

As fontes (Alegreya SC e Barlow Semi Condensed) vêm do Google Fonts. Sem internet, a página usa fontes parecidas do próprio aparelho.

## Por dentro

- HTML, CSS e JavaScript puros, sem build e sem bibliotecas.
- Montanhas em aquarela desenhadas em SVG com filtros de turbulência.
- Estado salvo em `localStorage` (chave `wyrmspan-placar-v1`), só no seu aparelho. Nada é enviado para servidor nenhum.

---

<details>
<summary><b>English</b></summary>

<br>

**Wyrmspan Scorer** is the Wyrmspan score pad as a web page. Fill it in on your phone or computer and it adds everything up for you.

- Live totals for 1 to 5 players.
- Coins and items are entered separately: 1 point per coin plus 1 per 4 items, rounded down.
- The winner is highlighted automatically, with the official tiebreaker (most dragons on player mat).
- Auto-saves in your browser. Tap **New game** twice to clear scores and keep names.
- Switch between Portuguese and English. The English labels match the printed pad.
- One self-contained `index.html` you can host anywhere.

**[▶ Open the scorer](https://matheussenra.github.io/wyrmspan-placar/)**

</details>

## Aviso

Projeto feito por fã, sem fins lucrativos e sem ligação com a Stonemaier Games. *Wyrmspan*, seu nome, arte e ícones são © Stonemaier Games. Os ícones da página foram recortados da ficha de pontuação do jogo só para facilitar o uso junto com a sua cópia. Se você é detentor dos direitos e quer que algo seja removido, abra uma issue.

O código está sob a [licença MIT](LICENSE). A arte do jogo não está incluída nessa licença.
