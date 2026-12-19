# Prática em sala — Etapa 2: "Card de produto"

**Pasta de trabalho:** `etapa-02-box-model/pratica-em-sala/` dentro do seu repositório.
Arquivos: `index.html` e `style.css`.

## Parte A — Explorando as caixas (10 min)
1. Abra no navegador a página que você fez na Etapa 1 e use o **DevTools (F12)**.
2. Clique em 3 elementos diferentes e anote o tamanho de **content, padding, border e margin** de cada um.
3. Descubra de onde vem o espaço padrão ao redor do `body`.

## Parte B — Montando o card (HTML)
Crie `index.html` com a estrutura:

```html
<div class="card">
  <h2 class="card-titulo">Fone Bluetooth</h2>
  <p class="card-descricao">Som potente, bateria para 30 horas e cancelamento de ruído.</p>
  <p class="card-preco">R$ 199,90</p>
  <button class="card-botao">Comprar</button>
</div>
```
Crie 3 cards (produtos diferentes) dentro de um `div` com a classe `vitrine`.

✅ Commit: `feat: estrutura HTML dos cards`

## Parte C — Aplicando o box model (CSS)
Em `style.css`:

1. **Reset:** `* { margin: 0; padding: 0; box-sizing: border-box; }`
2. `body` com `background-color` claro e `padding: 20px`.
3. `.card`:
   - `width: 300px`
   - `padding: 20px`
   - `border: 2px solid` (escolha a cor) e `border-radius: 10px`
   - `margin-bottom: 20px`
   - `background-color` branco
4. `.card-titulo` com `margin-bottom: 10px`.
5. `.card-preco` com `font-size: 1.5rem` e `margin: 15px 0`.
6. `.card-botao` com `padding: 12px 24px`, `border: none`, `border-radius` e cores.
7. **Experimento:** troque o reset para `box-sizing: content-box`, veja o card crescer e confirme no DevTools. Depois volte para `border-box`.

✅ Commit: `style: box model dos cards`

## Parte D — Unidades de medida
1. Troque o `width: 300px` do card por `width: 100%` + `max-width: 300px` e redimensione a janela. O que acontece?
2. Converta as fontes para `rem` e o padding do botão para `em`.
3. Crie uma `div` com `height: 100vh` e `background-color` diferente para ver a altura da tela.
4. Use `margin: 0 auto` em um container `.vitrine` com `max-width: 700px` para centralizá-lo.

✅ Commit: `style: unidades de medida`

## Parte E — Variáveis ⏳ (fica para a próxima aula)

> Ainda não foi dado em sala. Use como aquecimento da próxima aula: refatorar o card que a turma já tem pronto.
Refatore o CSS criando em `:root`:

```css
:root {
  --cor-primaria: ...;
  --cor-fundo: ...;
  --cor-texto: ...;
  --espaco: ...;
  --raio: ...;
}
```
Substitua **todas** as cores, o espaçamento e o `border-radius` repetidos por `var(...)`. Em seguida, mude **apenas** `--cor-primaria` e veja a página inteira mudar.

✅ Commit: `refactor: variáveis CSS`

## Desafio (quem terminar antes)
- ⏳ (depois da Parte E) Crie a classe `.tema-escuro` que sobrescreve as variáveis, aplique no `body` e veja o tema escuro funcionar sem alterar mais nada.
- Adicione `border-left: 5px solid var(--cor-primaria)` ao card como destaque.

## Checklist de entrega
- [ ] Reset com `box-sizing: border-box`
- [ ] Usou `width`, `max-width`, `padding`, `border`, `margin`
- [ ] Usou a forma curta de padding e margin
- [ ] Usou `px`, `%`, `rem`, e `vh` (ou `vw`)
- [ ] Centralizou com `margin: 0 auto`
- [ ] ⏳ Usou variáveis em `:root` (Parte E, próxima aula)
- [ ] Pelo menos 3 commits (partes B, C e D) e tudo no GitHub
