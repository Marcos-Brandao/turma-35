# Exercícios para casa — Etapa 2

**Pasta:** `etapa-02-box-model/exercicios-casa/`. Uma subpasta por exercício (`ex01`, `ex02`...), cada uma com `index.html` e `style.css` (quando houver).
Faça **um commit por exercício**.

---

## Exercício 1 — Contas do box model 🧮
Crie `ex01/respostas.md`. Para cada caixa, calcule a **largura total** (sem a margin) e o **espaço horizontal ocupado** (com a margin), em `content-box` **e** em `border-box`:

```css
/* A */ width: 200px; padding: 10px;           border: 2px solid;  margin: 5px;
/* B */ width: 300px; padding: 20px 30px;      border: 4px solid;  margin: 0 10px;
/* C */ width: 50%;   padding: 15px;           border: 1px solid;  /* pai com 800px */
```
Depois **confirme no DevTools** criando as 3 caixas e anote se bateu com sua conta.

## Exercício 2 — Caça-erros 🔍
`ex02/`: copie o código, descubra por que **a borda não aparece**, o **botão não tem espaçamento** e a **caixa não centraliza**, e corrija. Registre em comentário CSS o que estava errado.

```html
<div class="caixa">
  <button class="botao">Clique aqui</button>
</div>
```
```css
.caixa {
  border: 3px red;
  width: 400px;
  margin: auto 0;
}
.botao {
  padding: 10;
  margin 10px;
}
```

## Exercício 3 — Cartão de visita 💼
`ex03/`: monte um cartão de visita com:
- Largura de `350px` (usando `border-box`)
- Nome, profissão, e-mail e telefone
- Padding interno de `24px`, borda de `2px`, cantos arredondados
- Uma linha divisória usando só `border-bottom` em um elemento
- Centralizado na página com `margin`
- Cores em hexadecimal e espaçamentos em `rem` (as variáveis ficam para depois da próxima aula)

## Exercício 4 — Três cards com margens 🃏
`ex04/`: crie 3 cards (`div`) seguidos com **larguras diferentes**: `200px`, `50%` e `80vw`. Aplique margens diferentes (forma curta com 1, 2, 3 e 4 valores, um em cada card) e use o DevTools para conferir as medidas. Escreva em `ex04/anotacoes.md` o que cada forma de margin fez.

## Exercício 5 — Colapso de margens 🪗
`ex05/`: crie dois parágrafos em `div`s diferentes, o primeiro com `margin-bottom: 40px` e o segundo com `margin-top: 25px`. Meça a distância entre eles no DevTools e explique em `ex05/explicacao.md` por que **não** deu 65px.

## Exercício 6 — Unidades de medida 📏
`ex06/`: crie uma página com:
1. Um título com `font-size: 3rem`
2. Um parágrafo com `font-size: 1.125rem`
3. Um bloco com `width: 50%` dentro de um container de `600px`
4. Uma seção `height: 100vh` com um texto
5. Um bloco com `width: calc(100% - 100px)`

No `ex06/anotacoes.md`, escreva o valor **em px** de cada item que você consegue calcular (3rem, 1.125rem, 50% de 600px) e confira no DevTools.

## Exercício 7 — Tema por variáveis 🎨 ⏳ *(liberar só depois da aula de variáveis)*
`ex07/`: crie uma página (título, 3 parágrafos, 1 botão e 1 card) toda estilizada com variáveis `--cor-fundo`, `--cor-texto`, `--cor-primaria`, `--espaco` e `--raio`. Crie `.tema-claro` e `.tema-escuro` que sobrescrevem as cores. Altere **manualmente** a classe do `body` no HTML e veja a página trocar.

## Exercício 8 — Reproduza o layout 🧩
`ex08/`: reproduza este layout **só com o que você aprendeu** (sem flex/grid):
- Um **cabeçalho** (`div`) de largura total, com altura mínima de `80px`, padding e uma `border-bottom`
- Um **container central** de `max-width: 800px`
- Dentro, **3 caixas** em sequência (uma abaixo da outra), cada uma com fundo, padding, margin-bottom e borda
- Um **rodapé** com `padding` e fundo escuro

## Exercício 9 — Teoria 🧠
`ex09/respostas.md` com suas palavras:
1. Qual a diferença entre `padding` e `margin`? Dê um exemplo de quando usar cada um.
2. Por que usamos `box-sizing: border-box`?
3. Qual a diferença entre `em` e `rem`?
4. O que significa `margin: 0 auto`? Quando não funciona?
5. Por que `min-height` costuma ser melhor que `height` em caixas com texto?

---

## ⭐ Desafio extra — Botões com variantes
`ex10/`: crie um botão base `.botao` (padding, borda, raio, fonte em `rem`) e 4 variantes por classe (`.botao-primario`, `.botao-perigo`, `.botao-contorno`, `.botao-grande`). As cores devem ser escritas direto nas classes (depois da aula de variáveis, refatore para `var(...)`), e `.botao-contorno` deve usar apenas `border` e fundo transparente.

## Entrega
```bash
git add .
git commit -m "feat: exercícios da etapa 2"
git push
```
Envie o link do repositório no grupo da turma.

## Critérios de avaliação
| Critério | Peso |
|----------|------|
| Uso correto de padding, border, margin e width/height | 30% |
| `box-sizing: border-box` e cálculos corretos | 25% |
| Unidades de medida adequadas | 25% |
| Organização das pastas, indentação e commits | 20% |
