# SUPER KART RUSH 3D

Jogo de kart em 3D que roda no navegador. **Um arquivo só**: abra `index.html` e
está jogando — sem instalar nada, sem servidor, sem build.

Três circuitos, oito pilotos, itens, copa, contra-relógio e um modo de exploração
com câmera livre. Toda textura, som, geometria e música é **gerada por código**:
não existe um `.png`, um `.glb` nem um `.mp3` no projeto.

## Jogar

Abra `index.html` — no disco ou publicado. A única dependência externa é a
biblioteca **three.js**, buscada do unpkg, então a primeira abertura precisa de
internet.

### Modos

| Modo | O quê |
|---|---|
| **Corrida rápida** | uma corrida avulsa, sete adversários |
| **Copa Kart Rush** | os três circuitos em sequência, com pontos e um campeão |
| **Contra-relógio** | pista livre, três turbos e o fantasma da sua melhor volta |
| **Exploração** | câmera solta pelo circuito, enquanto a disputa acontece na pista |

Deixe a tela inicial parada por vinte e poucos segundos e a **demonstração**
entra sozinha: a IA corre, com HUD e tudo. Qualquer tecla devolve o comando.

### Controles

| Tecla | O quê |
|---|---|
| `W` `A` `S` `D` ou setas | dirigir |
| `SHIFT` | segurar para derrapar e carregar o mini-turbo |
| `ESPAÇO` | usar o item |
| `C` | trocar a câmera · `V` olhar para trás |
| `ESC` | pausar · `M` mutar |
| setas + `ENTER`/`ESPAÇO` | navegar os menus sem tirar as mãos do teclado |

Na Exploração: `W A S D` voam, `←→` giram, `Q E` sobem e descem, `SHIFT` acelera,
a roda do mouse muda a velocidade, `T`/`Y` pulam entre pontos de interesse — e um
clique na tela entrega a câmera ao mouse, que o `ESC` devolve.

Também funciona com controle (gamepad) e no toque.

## Publicar no GitHub Pages

1. Suba o repositório.
2. *Settings → Pages → Source: Deploy from a branch*, escolha a branch e a raiz (`/`).
3. Pronto: o `index.html` da raiz é a página.

O `.nojekyll` desliga o processamento do Jekyll — o site é estático e não precisa
dele.

Não há back-end, cookie, telemetria nem chamada de rede além do `three.js` do
unpkg. O único dado guardado é local, em `localStorage` (volume, ajustes e
recordes de volta), e é validado por tipo ao ser lido de volta.

## Sobre o código

`index.html` é **gerado** a partir de um projeto modular que vive fora deste
repositório (`_dev/`, mantido local): dez arquivos de fonte, um script de
montagem e um conjunto de sondas que rodam o jogo num navegador headless para
medir o que importa — quanto pneu encosta no asfalto, quantos desenhos custa um
quadro, se a corrida termina com todos os karts completando as voltas.

Quem for editar o jogo direto neste repositório está editando o **arquivo
montado**. É legítimo — ele é texto, está comentado e roda sozinho —, mas saiba
que a próxima montagem feita a partir de `_dev/` sobrescreve o que estiver aqui.

## Licença

O código do jogo é de quem o escreveu. `three.js` é MIT e vem de fora — não está
incluído neste repositório.
