# Etapa 2 — Box model

## Objetivos
Ao final, o aluno deve ser capaz de:
- Explicar que **todo elemento HTML é uma caixa** e nomear as camadas dela
- Controlar tamanho com `width` e `height`
- Usar `border`, `padding` e `margin` (inclusive nas formas curtas)
- Calcular o tamanho real de um elemento e usar `box-sizing: border-box`
- Escolher a unidade de medida certa (`px`, `%`, `em`, `rem`, `vw`, `vh`)
- Criar e usar **variáveis CSS** para centralizar cores e medidas *(⏳ fica para a próxima aula)*
- Inspecionar caixas no DevTools

## Roteiro sugerido

| Bloco | Conteúdo | Tipo |
|-------|----------|------|
| 0 | Revisão da Etapa 1 + commit do exercício de casa | Rápido |
| 1 | A ideia do box model + DevTools | Teoria + demo |
| 2 | Width e Height | Teoria + demo |
| 3 | Border | Teoria + demo |
| 4 | Padding e Margin | Teoria + demo |
| 5 | Cálculo do tamanho real e `box-sizing` | Teoria + demo |
| 6 | Unidades de medida | Teoria + demo |
| 7 | Variáveis CSS ⏳ *(ainda não dado: abre a próxima aula)* | Teoria + demo |
| 8 | Prática em sala | Mão na massa |
| 9 | Fechamento: commit/push + exercícios de casa | Fechamento |

---

## Bloco 0 — Revisão rápida
Perguntas-relâmpago da Etapa 1: diferença entre `div` e `span`, três formas de inserir CSS, classe vs id. Peça para alguém mostrar o repositório no GitHub e ver se o último push chegou.

Ritual do dia: criar a pasta `etapa-02-box-model` no repositório e, ao final de cada bloco prático, `git add .` → `git commit` → `git push`.

---

## Bloco 1 — A ideia do box model

### Tudo é caixa
Para o navegador, **cada elemento é um retângulo**, mesmo que pareça redondo ou sem forma. Esse retângulo tem 4 camadas, de dentro para fora:

```
┌───────────────────────── MARGIN ─────────────────────────┐
│   (espaço FORA da caixa, afasta os vizinhos)             │
│   ┌───────────────────── BORDER ─────────────────────┐  │
│   │   (a borda, a "moldura")                          │  │
│   │   ┌───────────────── PADDING ─────────────────┐   │  │
│   │   │  (espaço DENTRO, entre a borda e o conteúdo)│  │  │
│   │   │   ┌───────────── CONTENT ─────────────┐   │   │  │
│   │   │   │   texto, imagem... (width x height)│   │   │  │
│   │   │   └───────────────────────────────────┘   │   │  │
│   │   └───────────────────────────────────────────┘   │  │
│   └───────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

| Camada | Para que serve | Analogia (um quadro na parede) |
|--------|----------------|--------------------------------|
| **Content** | O conteúdo em si | A foto |
| **Padding** | Respiro interno | O espaço branco entre a foto e a moldura |
| **Border** | Contorno | A moldura |
| **Margin** | Distância dos vizinhos | O espaço na parede até o próximo quadro |

### Demo obrigatória: DevTools
1. Abra a página da Etapa 1 no navegador.
2. `F12` → aba **Elements** → clique em um elemento.
3. Na aba **Computed** (ou em *Styles* → rolando até o fim), aparece o **diagrama do box model** com as cores: azul (content), verde (padding), amarelo (border) e laranja (margin).
4. Passe o mouse sobre o elemento no HTML: o navegador **pinta as camadas na página**.


### Truque didático: enxergar as caixas
```css
* {
  outline: 1px solid red;
}
```
Mostra o contorno de todos os elementos sem alterar o tamanho (diferente da `border`). Excelente para depurar. Remover depois.

### Block vs inline (reforço da Etapa 1)
- **Elementos de bloco** (`div`, `p`, `h1`, `form`): ocupam a linha inteira e **respeitam** `width`, `height`, `padding` e `margin` em todos os lados.
- **Elementos inline** (`span`, `a`, `strong`): fluem no texto, **ignoram `width` e `height`** e a `margin` vertical. (Para mudar isso, existe o `display`, que vamos aprofundar nas próximas etapas. Um primeiro contato: `display: inline-block` e `display: block`.)

---

## Bloco 2 — Width e Height

```css
.caixa {
  width: 300px;
  height: 150px;
  background-color: lightblue;
}
```

- `width` = largura do **conteúdo**; `height` = altura do **conteúdo**.
- Se não definir `width`, um elemento de bloco ocupa **100% da largura disponível**.
- Se não definir `height`, a altura **se ajusta ao conteúdo** (é o comportamento mais saudável: evite fixar altura em textos).

### Limites flexíveis
```css
.caixa {
  width: 100%;
  max-width: 600px;   /* nunca passa de 600px */
  min-width: 200px;   /* nunca fica menor que 200px */
  min-height: 100px;  /* cresce se o conteúdo precisar */
}
```
`max-width` é o mais usado para criar conteúdo que se adapta a telas pequenas (será essencial na Etapa 8).

### Conteúdo maior que a caixa
Se o `height` é fixo e o texto não cabe, o texto **vaza** (overflow). A solução fica para a Etapa 9, mas vale a demonstração: por isso `min-height` é mais seguro que `height`.

---

## Bloco 3 — Border

Três informações: **espessura, estilo e cor**.

```css
.caixa {
  border-width: 2px;
  border-style: solid;
  border-color: #333;
}

/* forma curta (a mais usada): espessura estilo cor */
.caixa {
  border: 2px solid #333;
}
```

⚠️ **Sem o `border-style` a borda não aparece.** Esquecer o estilo é o erro nº 1.

| `border-style` | Aparência |
|----------------|-----------|
| `solid` | Linha contínua |
| `dashed` | Tracejada |
| `dotted` | Pontilhada |
| `double` | Dupla |
| `none` | Sem borda |

### Lados individuais
```css
.caixa {
  border-top: 4px solid red;
  border-bottom: 1px dashed gray;
  border-left: none;
}
```
Muito usado para sublinhados e destaques laterais (`border-left: 5px solid ...` em avisos e citações).

### Cantos arredondados (bônus que todo aluno ama)
```css
.caixa { border-radius: 10px; }   /* cantos suaves */
.foto  { border-radius: 50%; }    /* em um quadrado, vira círculo */
```

### `border` vs `outline`
- `border` **ocupa espaço** na caixa (conta no tamanho).
- `outline` **não ocupa espaço** (é desenhado por fora). O navegador usa outline no foco de campos.

---

## Bloco 4 — Padding e Margin

### Padding (espaço interno)
Afasta o **conteúdo** da borda. O **fundo** (`background-color`) **ocupa o padding**.

```css
.botao {
  background-color: royalblue;
  color: white;
  padding: 12px 24px;
}
```

### Margin (espaço externo)
Afasta a caixa dos **vizinhos**. A margin é **transparente** (o fundo da caixa **não** a preenche).

```css
.card {
  margin: 20px;
}
```

| | Padding | Margin |
|---|---------|--------|
| Fica | Dentro da borda | Fora da borda |
| Recebe o `background` | ✅ | ❌ |
| Serve para | Dar respiro ao conteúdo | Separar elementos |
| Pergunta-guia | "A cor/fundo deve cobrir esse espaço?" Sim → padding | Não → margin |

### Lados individuais
```css
.caixa {
  padding-top: 10px;
  padding-right: 20px;
  padding-bottom: 10px;
  padding-left: 20px;

  margin-left: 15px;
}
```

### Forma curta (decorar!)
Sentido **horário**, começando pelo topo: **T**op, **R**ight, **B**ottom, **L**eft (🕐 "TRouBLe").

```css
padding: 10px;                 /* todos os 4 lados */
padding: 10px 20px;            /* vertical (cima/baixo) | horizontal (esq/dir) */
padding: 10px 20px 30px;       /* topo | horizontal | base */
padding: 10px 20px 30px 40px;  /* topo | direita | base | esquerda */
```
Funciona igual para `margin`.

### Centralizando com `margin: auto`
Para centralizar horizontalmente um bloco **com largura definida**:
```css
.container {
  width: 600px;
  margin: 0 auto;   /* 0 em cima/baixo, auto nas laterais */
}
```
Só funciona na horizontal e em elementos de bloco com `width` (ou `max-width`) definida.

### Pegadinhas da margin
1. **Margens verticais colapsam:** duas margens verticais que se encontram **não somam**, vale a **maior**.
   ```css
   .a { margin-bottom: 30px; }
   .b { margin-top: 20px; }   /* o espaço entre eles é 30px, não 50px */
   ```
2. **Margens padrão do navegador:** `body` tem 8px de margin, `p` e `h1` têm margens verticais. Por isso as páginas "já nascem" com espaços. É comum "zerar" no início do CSS (ver reset abaixo).
3. **Margin negativa** existe (`margin-top: -10px`), mas é para casos especiais.

### O reset básico (para usar sempre)
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```
(O `box-sizing` é explicado no próximo bloco.)

---

## Bloco 5 — Tamanho real e `box-sizing`

### O comportamento padrão (`content-box`)
`width` e `height` medem **só o conteúdo**. Padding e border são **somados por fora**.

```css
.caixa {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

```
Largura total = width + padding esq + padding dir + border esq + border dir
              = 200   +    20      +     20      +     5     +     5
              = 250px
```
A caixa que você "pediu" com 200px ocupa **250px**. Esse é o motivo de layouts "estourarem".

Com margin de 10px nos dois lados, o **espaço ocupado** na linha seria 270px.

### A solução: `box-sizing: border-box`
Aqui `width` e `height` passam a incluir **padding e border**:

```css
.caixa {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 5px solid black;
}
/* Largura total = 200px (o conteúdo é que encolhe para 150px) */
```

| | `content-box` (padrão) | `border-box` ✅ |
|---|------------------------|-----------------|
| `width` mede | Só o conteúdo | Conteúdo + padding + border |
| Tamanho total | `width` + padding + border | Exatamente `width` |
| Previsível? | Não | **Sim** |

> **Regra do mercado:** use `box-sizing: border-box` em tudo, com o reset `* { box-sizing: border-box; }`. A margin **nunca** entra no cálculo (nem em um modo nem em outro).

### Demo ao vivo
Duas `div` iguais lado a lado, uma em cada modo, e o DevTools mostrando 250px vs 200px.

### Problema `width: 100%` + padding
```css
.campo {
  width: 100%;
  padding: 20px;
}
```
No `content-box` isso **estoura** a largura do pai (100% + 40px). Com `border-box`, fica certo.

---

## Bloco 6 — Unidades de medida

### Absolutas
| Unidade | Descrição | Uso |
|---------|-----------|-----|
| `px` | Pixel, tamanho fixo | Bordas, sombras, detalhes pequenos |

(Existem `cm`, `mm`, `pt`, `in`, mas são para impressão. Praticamente não usamos.)

### Relativas

| Unidade | É relativa a | Exemplo |
|---------|--------------|---------|
| `%` | Tamanho do **elemento pai** | `width: 50%` = metade do pai |
| `em` | `font-size` do **próprio elemento** (e herdado do pai) | `padding: 1em` |
| `rem` | `font-size` do elemento **raiz** (`html`), 16px por padrão | `font-size: 1.5rem` = 24px |
| `vw` | **1%** da largura da **janela** (viewport) | `width: 50vw` |
| `vh` | **1%** da altura da **janela** | `height: 100vh` = tela toda |

```css
html { font-size: 16px; }   /* padrão do navegador */

h1 {
  font-size: 2rem;    /* 32px */
}

.botao {
  font-size: 1rem;    /* 16px */
  padding: 0.5em 1em; /* 8px 16px: acompanha o tamanho da fonte do botão */
}

.hero {
  height: 100vh;      /* ocupa a altura inteira da tela */
}
```

### `em` vs `rem`
- `rem` sempre olha para a **raiz**: previsível.
- `em` olha para o elemento (e **acumula** em elementos aninhados: confuso).
- Recomendação: `rem` para fontes e espaçamentos globais; `em` para o interior de componentes (botões).

### Qual usar quando?

| Situação | Sugestão |
|----------|----------|
| Borda fina, sombra | `px` |
| Tamanho de fonte | `rem` (respeita a configuração de acessibilidade do usuário) |
| Largura que acompanha o pai | `%` ou `max-width` |
| Seção ocupando a tela toda | `vh` / `vw` |
| Espaçamentos em geral | `rem` (ou `px` para valores pequenos) |

### Bônus: `calc()`
Mistura unidades diferentes:
```css
.conteudo {
  width: calc(100% - 40px);
  height: calc(100vh - 80px);
}
```
Espaços ao redor do `-` e do `+` são obrigatórios.

---

## Bloco 7 — Variáveis CSS ⏳ (fica para a próxima aula)

> **Este bloco ainda não foi dado em sala.** 

### O problema
A mesma cor repetida em 30 lugares. Trocar a cor da marca exige achar todos.

### A solução: custom properties
```css
:root {
  --cor-primaria: #2563eb;
  --cor-fundo: #f4f6fb;
  --cor-texto: #1f2937;
  --espaco: 16px;
  --raio: 8px;
}

body {
  background-color: var(--cor-fundo);
  color: var(--cor-texto);
}

.botao {
  background-color: var(--cor-primaria);
  padding: var(--espaco);
  border-radius: var(--raio);
}
```

### Anatomia
- **Declarar:** nome com **dois hífens** na frente: `--nome: valor;`
- **Usar:** função `var(--nome)`
- `:root` = o elemento raiz (`html`), então as variáveis ficam **disponíveis na página inteira**
- Nomes **diferenciam** maiúsculas de minúsculas. Use hífen e nomes que digam a **função**: `--cor-primaria`, não `--azul`.
- Valor reserva: `var(--cor-extra, #ccc)` usa `#ccc` se a variável não existir.

### Escopo
A variável vale no elemento onde foi declarada **e nos filhos dele**. Dá para sobrescrever em um trecho:

```css
:root { --cor-primaria: #2563eb; }

.tema-escuro {
  --cor-primaria: #93c5fd;
  --cor-fundo: #111827;
  --cor-texto: #f9fafb;
}
```
Qualquer elemento dentro de `.tema-escuro` passa a usar as cores novas. Truque que vai render muito (tema claro/escuro).

### Variáveis com unidades e `calc`
```css
:root { --espaco: 1rem; }

.card {
  padding: var(--espaco);
  margin-bottom: calc(var(--espaco) * 2);
}
```

### Boas práticas
- Declare as variáveis **no topo do CSS**, em `:root`.
- Agrupe por tipo: cores, espaçamentos, raios, fontes.
- Não crie variável para tudo, só para valores que **se repetem** ou que podem **mudar**.

---

## Cola rápida

```css
* { margin: 0; padding: 0; box-sizing: border-box; }

width / height / max-width / min-height
border: 2px solid #333;      border-radius: 8px;
padding: T D B E;            margin: 0 auto;   (centraliza bloco com largura)
T R B L → sentido horário: 1 valor | 2 (V H) | 3 | 4

Unidades: px fixo | % do pai | rem da raiz | em do elemento | vw vh da tela
:root { --cor: #123; }       var(--cor)      (⏳ próxima aula)
```

## Perguntas para checar a turma
1. Quais são as 4 camadas do box model, de dentro para fora?
2. Qual a diferença entre padding e margin?
3. Um elemento com `width: 300px; padding: 20px; border: 5px solid` tem quantos px de largura total em `content-box`? E em `border-box`?
4. O que `margin: 10px 20px` faz?
5. Por que a borda não aparece quando esqueço o `border-style`?
6. Quando uso `rem` e quando uso `%`?
7. ⏳ (depois do Bloco 7) Como declaro e uso uma variável CSS?
8. Como centralizo uma `div` horizontalmente?

> Resposta da pergunta 3: `content-box` = 300 + 40 + 10 = **350px**; `border-box` = **300px**.
