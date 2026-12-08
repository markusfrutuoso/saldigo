# Saldigo - Resumo financeiro

Tela do Saldigo, o app de controle financeiro do Projeto Fintech (FIAP, Fase 4), feita com HTML, CSS e Tailwind CSS.

A tela escolhida foi o **Resumo financeiro**, que é a tela principal do protótipo da Fase 2. Nela a pessoa vê:

- quanto tem em conta, com atalhos para registrar despesa, entrada, investimento e objetivo
- o resumo do mês (entradas, saídas, investido e quanto ainda sobra do orçamento)
- um alerta quando uma categoria passa do limite
- os gastos por categoria e os gastos por dia
- as últimas movimentações

Os dados são fictícios.

| Desktop | Celular |
|---|---|
| ![Desktop](docs/preview-desktop.png) | ![Celular](docs/preview-mobile.png) |

## Como abrir

Abra o arquivo **`dist/index.html`** no navegador.

Não precisa instalar nada nem rodar o build: o CSS já está gerado em `dist/css/styles.css` e as fontes e imagens estão dentro de `dist/`, então a tela abre até sem internet.

## Tecnologias

- HTML5
- CSS3
- Tailwind CSS 4 (pelo Tailwind CLI)

Não usei JavaScript. Os gráficos são feitos só com CSS (o de rosca com `conic-gradient` e o de barras com classes do Tailwind) e o menu "Mais" do celular usa a tag `<details>`.

## Estrutura

```
saldigo-web/
├── src/
│   └── input.css        arquivo de entrada do Tailwind (cores, fontes e componentes)
├── dist/
│   ├── index.html       a tela
│   ├── css/styles.css   CSS gerado pelo Tailwind
│   ├── fonts/           fontes Inter e Manrope
│   └── img/             ícone do Saldigo
├── docs/                imagens deste README
├── package.json
└── .gitignore
```

Segui a estrutura do capítulo de Tailwind: `src` com o arquivo de entrada e `dist` com a versão final do projeto.

## Identidade visual

As cores e as fontes são as mesmas do protótipo da Fase 2 e estão definidas no `@theme` do `src/input.css`:

- verde-petróleo `#007F87` como cor principal (botões e destaques)
- azul-escuro `#102A43` no menu lateral e no cartão de saldo
- cinza `#5E6F84` para textos secundários
- fundo `#F4F7FA` e bordas `#E1E8EF`
- verde para entradas, vermelho para limite excedido e laranja para alertas
- uma cor para cada categoria de gasto
- Manrope nos títulos e valores e Inter no restante do texto

Os cartões têm o mesmo raio de borda (14px), a mesma borda e a mesma sombra. Os padrões que se repetem (cartão, botões, tabela, menus, selos e barras) viraram classes no `input.css` com `@apply`; o resto usa as classes do Tailwind direto no HTML.

## Responsividade

Fiz primeiro para o celular e depois ajustei para telas maiores com os prefixos do Tailwind (`sm:`, `md:`, `lg:` e `xl:`).

- **Celular:** a tela fica parecida com um app. O menu lateral vira uma barra fixa embaixo, só com ícones, com um botão no meio para nova movimentação e um "Mais" com as outras opções. As movimentações viram uma lista com a categoria e a data embaixo do nome.
- **Tablet:** o resumo do mês fica em três colunas e a tabela ganha as colunas de categoria e data.
- **Notebook (a partir de 1024px):** aparece o menu lateral fixo.
- **Telas grandes (a partir de 1280px):** os cartões ficam lado a lado e a tabela mostra também o tipo da movimentação.

## O que mudou em relação à Fase 2

A ideia da tela é a mesma do protótipo, mas fiz alguns ajustes:

- Os três cartões do topo (gastos do mês, disponível no orçamento e movimentações registradas) viraram um cartão de **valor em conta** com atalhos e um cartão de **resumo do mês** com entradas, saídas, investido e a barra do orçamento. Assim a pessoa vê primeiro quanto tem e depois para onde o dinheiro foi.
- As últimas movimentações eram três cartões e viraram uma **tabela**, que mostra mais itens e segue o padrão de tabelas do curso.
- O período foi até o dia 08 para os gráficos baterem com as movimentações listadas.
- A versão para celular foi pensada à parte, com a barra de navegação embaixo, como em um app.

## Como gerar o CSS de novo

Só é preciso se for mudar o visual. Precisa do Node.js instalado.

```bash
npm install
npm run build   # gera o dist/css/styles.css
npm run dev     # fica atualizando o CSS enquanto edita (--watch)
```

## Créditos

- Fontes [Inter](https://github.com/rsms/inter) e [Manrope](https://github.com/sharanda/manrope), com licença SIL Open Font License (os arquivos de licença estão em `dist/fonts/`).
- Ícones em SVG direto no HTML.
- Projeto acadêmico do curso de Análise e Desenvolvimento de Sistemas da FIAP.
