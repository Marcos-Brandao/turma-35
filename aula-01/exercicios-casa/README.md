# Exercícios para casa — Etapa 1

**Pasta:** `etapa-01-basico/exercicios-casa/`
Crie uma subpasta para cada exercício (`ex01`, `ex02`...) com seu próprio `index.html` e, quando houver, `style.css`.
Faça um **commit por exercício**.

---

## Exercício 1 — Caça-erros 🔍
Copie o código abaixo para `ex01/index.html`, abra no navegador e **encontre e corrija todos os erros** (há pelo menos 8). Escreva em um comentário HTML, no topo, a lista do que você corrigiu.

```html
<html>
<head>
  <title>Pagina quebrada
  <meta charset="UTF-8">
</head>
<body>
  <h1>Meu site</h2>
  <p>Este é um parágrafo <strong>importante</p></strong>
  <p>Outro parágrafo
  <form>
    <label>Nome</label>
    <input type="text" id="nome" id="sobrenome">
    <input type="email" placeholder="Seu email">
    <input type="submit">
  </form>
</body>
```

Dicas: faltam `DOCTYPE`, `lang`, fechamentos, o `label` não está ligado ao campo, há atributo duplicado e os inputs não têm `name`.

## Exercício 2 — Meu currículo em HTML 📄
Crie `ex02/index.html` com:
- `h1` com seu nome e `p` com um resumo
- `h2` para cada seção: Formação, Habilidades, Contato
- Use `div` para agrupar cada seção e `span` para destacar palavras-chave
- Respeite a hierarquia de títulos (um só `h1`)

Sem CSS ainda. O foco é estrutura e semântica.

## Exercício 3 — Formulário de cadastro 📝
Crie `ex03/index.html` com um formulário de cadastro contendo:
- Nome, e-mail, senha, confirmar senha
- Data de nascimento
- Gênero ou turno com `radio`
- "Aceito os termos" com `checkbox`
- Botão enviar
- `label`, `id` e `name` em todos; `required` onde fizer sentido; `placeholder` onde ajudar

## Exercício 4 — Estilizando 🎨
Pegue o Exercício 3 e crie `ex03/style.css` (ou um novo `ex04`) usando **obrigatoriamente**:
- [ ] Seletor de tag (`body`, `h1`...)
- [ ] Seletor de classe (pelo menos 2 classes)
- [ ] Seletor de id (1 uso)
- [ ] Seletor descendente (`form label`, por exemplo)
- [ ] Seletor de agrupamento
- [ ] `color` e `background-color` em formatos diferentes: nome, hex, rgb e rgba

Escolha uma paleta de 4 cores em coolors.co e use **só** essas cores.

## Exercício 5 — Paleta de cores 🌈
Crie `ex05/index.html` com 6 `div`, cada uma com uma classe diferente (`.cor1`... `.cor6`) e `background-color` diferente. Dentro de cada uma, escreva o valor da cor usado.
Desafio: use as 6 `div` com os formatos nome, hex curto (`#f00`), hex longo, rgb, rgba e hsl.

## Exercício 6 — Pesquisa e explicação 🧠
Crie `ex06/respostas.md` e responda **com suas palavras** (2 a 4 linhas cada):
1. Qual a diferença entre `<head>` e `<header>`?
2. O que é uma tag vazia? Dê 3 exemplos.
3. Por que usar `<button>` em vez de `<div>` para um botão?
4. Qual a diferença entre `class` e `id`? Quando usar cada um?
5. Por que o CSS externo é preferido em relação ao inline?
6. O que faz o atributo `name` em um `input`?

---

## Desafio extra ⭐ (opcional)
Crie uma página "Cardápio" de uma lanchonete fictícia: título, 3 categorias (`h2`), itens com `p` e preço em `span`, e um formulário de pedido com nome, telefone e escolha de retirada ou entrega. Estilize com sua paleta.

## Entrega
```bash
git add .
git commit -m "feat: exercícios da etapa 1"
git push
```
Envie o link do seu repositório (e do GitHub Pages, se ativou) no grupo da turma.

## Critérios de avaliação
| Critério | Peso |
|----------|------|
| HTML válido e bem indentado | 25% |
| Uso correto das tags e semântica | 25% |
| CSS externo com os seletores pedidos | 25% |
| Organização das pastas e commits claros | 15% |
| Respostas teóricas | 10% |
