<div align="center">

<img src="assets/logo.png" alt="Yaiza" width="120">

# Closetinho da Yaiza

**Um joguinho de vestir a Yaiza: escolha tops, saias, meias, sapatos e joias e monte o look do dia.**

Feito para abrir direto no navegador, no celular ou no computador, sem instalar nada.

</div>

---

## Sobre o jogo

O Closetinho da Yaiza é um jogo de vestir em que você monta o visual da personagem Yaiza dentro do quarto dela. São 47 peças desenhadas à mão, divididas em seis abas, e dá para combinar tudo do jeito que quiser.

Cada pessoa que abre o jogo começa com a Yaiza sem roupa: nada fica salvo entre uma visita e outra.

## Como jogar

1. Toque numa das **abas** para escolher a categoria.
2. Toque numa **peça** para vestir. Toque de novo para tirar.
3. Use as **setas** para passar de página quando a categoria tiver mais de 6 peças.
4. **Arraste a roupa** no corpo da Yaiza para ajustar a posição (veja abaixo).
5. Toque em **Baixar menu** para ver a Yaiza inteira sem o menu na frente, e em **Subir menu** para voltar.
6. Monte o look e toque em **Tirar foto** para salvar a imagem.

| Aba | O que tem |
|---|---|
| Tops | Camisetas, cropped, sutiã, corselet, regatão, correntes e as jaquetas |
| Baixo | Saias, shorts, bermudão, biquíni e jardineira baixada |
| Inteiros | Bodies e jardineira (peças que cobrem em cima e embaixo) |
| Meias | Meias-calças, meiinhas, 7/8, polainas e liga |
| Sapatos | Plataforma, chinelo e tênis |
| Joias | Colares, gargantilhas, correntes, cinto e brincos |

### Arrastar e ajustar as roupas
- **Arrastar**: toque numa roupa vestida e arraste para mover. O jogo acompanha só as partes pintadas da peça, então dá para pegar a roupa que está por baixo de outra.
- **Tamanho**: use os botões **−** e **+** da barra que aparece no canto, faça o gesto de pinça com dois dedos ou use a rodinha do mouse.
- **Voltar**: o botão da barra devolve a peça ao lugar original. Tirar a peça também zera o ajuste.
- Toque num espaço vazio para fechar a barra.

### Uma peça de cada tipo
Só dá para usar **uma peça por tipo**: uma de cima, uma de baixo, uma meia, um sapato, um colar, um brinco, um cinto e uma jaqueta (a jaqueta pode ir por cima da peça de cima). Ao escolher uma peça **inteira**, o jogo tira a de cima e a de baixo, e escolher uma de cima ou de baixo tira a inteira. Quando isso acontece, aparece um aviso na tela.

### Botões do topo
- **Surpresa**: monta um look aleatório.
- **Tirar tudo**: deixa a Yaiza sem roupa de novo.
- **Tirar foto**: baixa o look em PNG (no celular, abre o menu de compartilhar).
- **Baixar menu / Subir menu**: esconde ou mostra o painel de peças.

## Estrutura do repositório

```
closetinho-da-yaiza/
├── index.html          # o jogo inteiro: página, estilo e código
├── favicon.png
├── assets/
│   ├── cenario.webp    # fundo do quarto
│   ├── yaiza.webp      # a personagem
│   ├── logo.png        # carinha da Yaiza no cabeçalho
│   ├── itens/          # as roupas, já recortadas rente e posicionadas
│   └── thumbs/         # miniaturas mostradas nos quadradinhos
└── README.md
```

## Como funciona por dentro

- É uma página única em HTML, CSS e JavaScript puro, sem bibliotecas e sem etapa de build.
- O palco tem a proporção de 1104 × 2208. Cada roupa é uma imagem transparente colocada por cima da Yaiza em uma posição fixa, e a ordem das camadas é definida pelo campo `z`.
- A lista de peças fica na constante `ITENS` dentro do `index.html`. Cada peça tem `id`, `tab` (aba), `slot` (tipo), `nome`, `z` (camada), `x` e `y` (posição) e `w` e `h` (tamanho), tudo em pixels do palco.
- Os ajustes feitos arrastando ficam só na memória da página e somem ao recarregar.

### Ajustar a posição padrão de uma roupa
Procure a peça pelo `nome` na constante `ITENS` e mude `x` e `y` (posição) ou `w` e `h` (tamanho). Recarregue a página para ver o resultado.

### Adicionar uma roupa nova
1. Recorte a peça em PNG transparente, sem margem sobrando, e salve como `.webp` em `assets/itens/`, no tamanho em que ela vai aparecer no palco.
2. Salve uma miniatura (cerca de 220 px) em `assets/thumbs/` com o mesmo nome.
3. Acrescente uma linha na constante `ITENS` do `index.html`, copiando uma peça da mesma aba e trocando `id`, `nome`, `x`, `y`, `w` e `h`. Peças do mesmo `slot` não podem ser usadas juntas.

## Rodar no seu computador

Basta abrir o `index.html`. Só o botão de foto precisa de um endereço de internet (por exemplo o do GitHub Pages) ou de um servidor local:

```bash
python -m http.server 8000
# depois abra http://localhost:8000
```

## Publicar no GitHub Pages

1. Envie o conteúdo da pasta para um repositório no GitHub, com o `index.html` na raiz.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Em 1 a 2 minutos o jogo abre em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Créditos

Toda a arte do jogo (a personagem Yaiza, o cenário, as roupas e as joias) foi desenhada por **@Homemmaluco**, no Telegram: [t.me/Homemmaluco](https://t.me/Homemmaluco).

A arte pertence ao artista. Não reutilize nem redistribua as imagens sem pedir autorização a ele.
