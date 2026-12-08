# Saldigo: Resumo financeiro

Tela **Resumo financeiro** do **Saldigo**, a solução de controle financeiro do Projeto Fintech (FIAP, Fase 4).
É a recriação, com **HTML5, CSS3 e Tailwind CSS**, da Tela 1 do protótipo desenhado na Fase 2.

A tela mostra, em um só lugar:

- o valor em conta, com ações rápidas (despesa, entrada, investimento e objetivo);
- o resumo do mês: entradas, saídas, valor investido e quanto resta do orçamento;
- o alerta de categoria que passou do limite;
- os gastos por categoria, em gráfico de rosca e barras de progresso;
- os gastos por dia, em gráfico de barras;
- a tabela com as últimas movimentações.

> Todos os dados são fictícios, criados só para esta atividade.

| Desktop (1280 px) | Celular (390 px) |
|---|---|
| ![Tela no desktop](docs/preview-desktop.png) | ![Tela no celular](docs/preview-mobile.png) |

## Como abrir

1. Baixe o repositório (**Code > Download ZIP**) ou clone com `git clone`.
2. Abra o arquivo **`dist/index.html`** no navegador (dois cliques).

Não é preciso instalar nada, rodar build nem usar servidor: o CSS final já está gerado em `dist/css/styles.css`,
as fontes e as imagens estão na pasta `dist/` e todos os caminhos são relativos. A tela funciona sem internet.

A pasta `dist/` segue a estrutura do capítulo de Tailwind CSS: ela guarda a versão final do projeto (HTML, CSS, imagens e fontes),
e a pasta `src/` guarda o arquivo de entrada do Tailwind.

## Regras da atividade atendidas

| Regra | Como foi atendida |
|---|---|
| Uma única tela ligada à Fintech | Só o `dist/index.html`, com o Resumo financeiro do Saldigo; os links do menu apontam para `#` |
| Celular | Barra inferior só com ícones e menu "Mais" com `<details>` (HTML nativo, não é JavaScript) |
| HTML e CSS separados | Estilos em `src/input.css` (fonte) e `dist/css/styles.css` (gerado); o HTML não tem `<style>` nem `style=""` |
| Sem JavaScript | Nenhum `<script>`; os gráficos são feitos só com CSS (`conic-gradient` e barras com classes do Tailwind) |
| Tailwind CSS | Tailwind CSS v4 pelo CLI (`@tailwindcss/cli`), com `@theme`, `@layer` e `@apply` |
| Responsividade | Mobile first, com os prefixos `sm:`, `md:` e `lg:`; testada em 320, 375, 768, 1280 e 1440 px, sem rolagem horizontal |
| Identidade visual única | Cores, fontes, raios e sombra definidos uma vez em `@theme` e reaproveitados em toda a tela |

## Estrutura

```
saldigo-web/
├── src/
│   └── input.css         # entrada do Tailwind: @import, @theme (identidade visual) e componentes
├── dist/                 # versão final do projeto
│   ├── index.html        # a tela (HTML semântico)
│   ├── css/styles.css    # CSS gerado pelo Tailwind e linkado no HTML
│   ├── fonts/            # Inter e Manrope (woff2, licença SIL OFL)
│   └── img/              # ícone do Saldigo e favicon
├── docs/                 # capturas usadas neste README
├── .vscode/              # extensões recomendadas, configurações e tarefas do VS Code
├── package.json          # scripts "build" e "dev"
└── .gitignore            # ignora node_modules/ (a pasta dist/ fica no repositório)
```

## Identidade visual

Os valores vêm das variáveis do protótipo no Figma (Fase 2) e estão em `src/input.css`, na diretiva `@theme`.

| Token | Valor | Uso |
|---|---|---|
| `brand-600` | `#007F87` | Cor principal: botões, links e destaques (tons de `brand-50` a `brand-900`) |
| `navy-900` | `#102A43` | Menu lateral e cartão de saldo |
| `ink` | `#17324D` | Títulos e texto principal |
| `muted` | `#5E6F84` | Texto secundário e rótulos (o `#62748A` do Figma, um tom mais escuro para chegar ao contraste 4,5:1) |
| `page` | `#F4F7FA` | Fundo da página |
| `line` | `#E1E8EF` | Bordas, divisórias e trilha das barras |
| `positive` | `#287B55` | Entradas (sempre com sinal `+`) |
| `negative` | `#B94444` | Limite excedido e notificação |
| `warning` | `#AD6715` | Alertas |
| `cat-*` | 6 cores | Uma por categoria: moradia, alimentação, transporte, lazer, compras e assinaturas |

- **Fontes:** Manrope nos títulos e valores (`font-display`) e Inter no texto (`font-sans`), com fontes do sistema como reserva.
- **Superfícies:** todo cartão usa a classe `.card`: raio de 14 px (`rounded-card`), borda `line` e a sombra `shadow-card`.
- **Controles:** raio de 8 px (`rounded-control`) em botões, itens de menu e blocos internos; etiquetas e avatares são totalmente arredondados.
- **Componentes** (`@layer components`), só para padrões que se repetem; o resto usa as classes utilitárias direto no HTML: `.card`, `.btn-primary`, `.btn-secondary`, `.section-link`, `.nav-link`, `.tab-link`, `.sheet-link`, `.quick-action`, `.category-icon`, `.badge`, `.table-head`, `.table-data`, `.progress-track`, `.progress-bar` e `.donut`.
- **Valores:** entradas em verde com `+`, saídas em azul-escuro com `−`; situação sempre com texto, nunca só com cor.

## Responsividade

| Largura | Layout |
|---|---|
| Celular (até 639 px) | Pensado como app: saudação no topo, cartões compactos em uma coluna, resumo do mês em lista, e movimentações como lista com ícone da categoria (categoria e data embaixo do nome) |
| Tablet (640 a 1023 px) | Resumo do mês em 3 blocos; a tabela ganha cabeçalho e as colunas Categoria (`sm:`) e Data (`md:`) |
| Desktop (a partir de 1024 px) | Menu lateral fixo (`lg:`), grade de 3 e de 5 colunas, e a coluna Tipo na tabela |

No celular e no tablet, o menu lateral vira uma **barra inferior só com ícones** (cada um com o nome para leitores de tela): Resumo, Movimentações, o botão central de nova movimentação, Investimentos e "Mais". O "Mais" abre Categorias, Limites, Recorrências, Objetivos e Sair com o elemento nativo `<details>`, sem JavaScript.
Testado sem rolagem horizontal de 320 a 1440 px.

## Acessibilidade

- `lang="pt-BR"`, `<title>` descritivo e um único `h1`, com `h2` em cada seção.
- Elementos semânticos: `header`, `nav`, `main`, `section`, `aside` e `footer`.
- Tabela com `caption`, `th scope="col"` e `th scope="row"`; no celular o cabeçalho some da tela, mas continua para leitores de tela.
- Ícones decorativos com `aria-hidden="true"`; links só com ícone têm o nome em texto oculto (`sr-only`) ou `aria-label`.
- Gráficos com descrição em texto (`aria-label` ou texto oculto para leitores de tela).
- Foco visível em todos os links e botões, e um link "Pular para o conteúdo".
- Contraste de texto de pelo menos 4,5:1 (WCAG AA) e HTML sem erros no html-validate.

## Como recriar o CSS

Só é preciso para alterar o visual. Requer [Node.js](https://nodejs.org/).

```bash
npm install      # instala o Tailwind CSS e o CLI
npm run build    # gera dist/css/styles.css (minificado)
npm run dev      # gera e fica observando alterações (--watch)
```

O comando usado é o do curso: `npx @tailwindcss/cli -i ./src/input.css -o ./dist/css/styles.css`.

## Desenvolvimento no VS Code

Ao abrir a pasta no VS Code, ele sugere a extensão **Tailwind CSS IntelliSense**, que completa as classes no HTML.
O `input.css` é tratado como Tailwind, sem aviso de erro em `@theme` e `@apply`.
Em **Terminal > Executar Tarefa**, as tarefas *Tailwind: gerar CSS (build)* e *Tailwind: observar alterações (dev)* rodam os scripts acima.

## Créditos

- Fontes [Inter](https://github.com/rsms/inter) e [Manrope](https://github.com/sharanda/manrope), licença SIL Open Font License (cópias em `dist/fonts/`).
- Ícones desenhados em SVG direto no HTML.
- Projeto acadêmico do curso de Análise e Desenvolvimento de Sistemas da FIAP.
