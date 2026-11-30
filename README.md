# Jokenpo

Jogo de **pedra, papel e tesoura** contra o computador, feito com HTML, CSS e JavaScript puro. Escolha uma jogada, veja o que o PC escolheu e acompanhe o placar.

🔗 **Demo:** [evssousa.github.io/jokenpo](https://evssousa.github.io/jokenpo/)

<p align="center">
  <img src="img/preview.gif" alt="Partida de Jokenpo: o jogador escolhe pedra, papel e tesoura e o placar mostra derrota, vitórias e empate" width="520">
</p>

## Como jogar

1. Clique em uma das três mãos do lado **Você**: pedra, papel ou tesoura.
2. O computador sorteia a jogada dele, que acende do lado **PC**.
3. A mensagem embaixo diz o que o PC escolheu e se você ganhou, perdeu ou empatou.
4. O placar soma um ponto para quem vencer a rodada. Em caso de empate, ninguém pontua.

| Sua jogada | Vence | Perde para |
| :---: | :---: | :---: |
| Pedra | Tesoura | Papel |
| Papel | Pedra | Tesoura |
| Tesoura | Papel | Pedra |

## Funcionalidades

- Jogadas contra o computador, sorteadas de forma aleatória a cada rodada
- Placar que acumula os pontos do jogador e do PC
- Destaque visual nas escolhas de cada rodada (as mãos não escolhidas ficam esmaecidas)
- Mensagem de resultado a cada rodada (vitória, derrota ou empate)
- Efeito de destaque ao passar o mouse sobre as opções

## Tecnologias

- **HTML5**: estrutura do placar e das opções
- **CSS3**: layout com Flexbox, posicionamento dos placares e estados de seleção
- **JavaScript (puro)**: sorteio com `Math.random()`, regras do jogo e atualização da tela (DOM)
- **GitHub Pages**: hospedagem

## Estrutura do projeto

```
jokenpo/
├── img/
│   ├── pedra.png
│   ├── papel.png
│   ├── tesoura.png
│   └── preview.gif   # animação usada neste README
├── index.html        # estrutura da página
├── style.css         # estilos
├── script.js         # regras do jogo e placar
└── README.md
```

## Como rodar localmente

Clone o repositório e abra o arquivo no navegador:

```bash
git clone https://github.com/evssousa/jokenpo.git
cd jokenpo
```

Depois, abra o `index.html` no navegador (duplo clique no arquivo ou, no VS Code, use a extensão Live Server).

## Como funciona

1. Cada jogada tem um número: **1** para pedra, **2** para papel e **3** para tesoura.
2. Ao clicar em uma imagem, o HTML chama `jogar(escolha)` com o número da jogada.
3. A função sorteia a jogada do PC com `Math.random()` e compara as duas escolhas em uma sequência de `if / else if`, que cobre as 9 combinações possíveis.
4. Conforme o resultado, atualiza a mensagem, soma o ponto de quem ganhou, destaca as mãos escolhidas (classe `selecionado`) e atualiza o placar na tela.

## Ideias de melhorias futuras

- Simplificar as regras: as 9 combinações podem virar uma tabela ou uma conta com resto da divisão (`%`), em poucas linhas
- Mostrar o cursor de clique (`cursor: pointer`) e permitir jogar pelo teclado
- Trocar os links `<a>` sem `href` por `<button>` e adicionar `alt` nas imagens, para melhorar a acessibilidade
- Botão para zerar o placar e jogo em melhor de 3 ou 5
- Pequena animação antes de mostrar a jogada do PC
- Adaptar o layout para telas pequenas

## Autor

Feito por **Everson Sousa**

[![GitHub](https://img.shields.io/badge/GitHub-evssousa-181717?logo=github&logoColor=white)](https://github.com/evssousa)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-evssousa-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/evssousa)
