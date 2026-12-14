# O INEFÁVEL — uma coleção de tudo aquilo que não soube ser esquecido

Museu virtual em HTML, CSS e JavaScript puros (sem dependências). No centro da galeria, a carta
"A Biblioteca de Tudo Aquilo que Fomos"; ao redor, 20 canções de Baco Exu do Blues, cada uma
ligada a um trecho da carta.

## Como abrir
Dê dois cliques em `index.html`. (As fontes vêm do Google Fonts; sem internet o site usa Georgia/Times.)
Para hospedar: envie a pasta inteira para qualquer hospedagem estática (GitHub Pages, Netlify...).

## Como navegar
Arrastar, roda do mouse, setas ← → (ou A/D), PageUp/PageDown, Home/End, botões da parte de baixo e
trilho de posição. `C` vai à carta, `M` silencia, `Esc` fecha janelas. Clique em um quadro para ampliá-lo;
clique na carta para ler. O livro do pedestal abre a playlist no Spotify.

## Onde mexer
- Obras, textos de diálogo e trechos da carta: `js/script.js`, lista `OBRAS` (topo do arquivo).
- Capas: `assets/images/<nome>.jpg` (o nome vem do campo `capa`). Se o arquivo faltar, aparece um espaço reservado identificado.
- Texto da carta: `index.html`, dentro de `#ms-body` (fonte em `texto/carta.txt`).
- Cores, molduras, luzes: `css/style.css` (variáveis no topo).
- Player oficial do Spotify: campo `embed` de cada obra (`{ t: 'track', id: '...' }`). Sem `embed`, o botão abre a busca no Spotify.

## Direitos
Projeto autoral, sem fins comerciais. Capas e músicas pertencem aos seus titulares. Nenhum áudio protegido
é distribuído; a trilha ambiente é gerada no navegador e a música de Baco toca só pelo player incorporado oficial.
