# Prática em sala — Etapa 1: "Minha primeira página"

Objetivo: construir, passo a passo com o professor, uma página de apresentação com um formulário de contato e estilizá-la.

**Pasta de trabalho:** `etapa-01-basico/pratica-em-sala/` dentro do seu repositório.

## Parte A — HTML

1. Crie `index.html` e gere a estrutura básica (`!` + Tab).
2. Mude o `<title>` para `Minha primeira página`.
3. Dentro do `<body>`, crie:
   - Um `<h1>` com seu nome
   - Um `<p>` curto sobre você (2 ou 3 linhas)
   - Um `<h2>` "Minhas habilidades" e, abaixo, um `<p>` com pelo menos um trecho em `<span>`, por exemplo: `Estou aprendendo <span>HTML</span> e <span>CSS</span>`
   - Um `<div>` que agrupa uma seção "Objetivo" com um `<h2>` e um `<p>`
4. Crie um formulário "Fale comigo" com:
   - `form` (`action="#"` e `method="post"`)
   - Campo **nome** (`text`, obrigatório)
   - Campo **e-mail** (`email`, obrigatório)
   - Campo **data de nascimento** (`date`)
   - Grupo **radio** "Como me conheceu?" com 2 opções (mesmo `name`)
   - Botão de enviar (`type="submit"`)
   - Todos os inputs com `label` ligado via `for`/`id` e com `name`
5. Salve, abra com o Live Server e confira.

✅ **Commit:** `git add .` → `git commit -m "feat: estrutura HTML da página"` → `git push`

## Parte B — CSS

1. Crie `style.css` na mesma pasta e conecte no `<head>` com `<link>`.
2. Estilize com seletores de **tag**:
   - `body` com `background-color` e `color` de texto
   - `h1` e `h2` com cores diferentes
3. Crie **classes** e aplique no HTML:
   - `.destaque` para os `span` (cor de texto + `background-color`)
   - `.secao` para as `div`, com um `background-color` diferente do body
4. Use o seletor de **id** em um elemento (por exemplo `#formulario` no form).
5. Use o seletor **descendente** `.secao p` para mudar a cor dos parágrafos dentro das seções.
6. Use o seletor de **agrupamento** `h1, h2 { ... }` para aplicar algo em comum.
7. Use **cada formato de cor** ao menos uma vez: nome, hex, rgb e rgba (ou hsl).

✅ **Commit:** `git commit -m "style: adiciona CSS externo com seletores e cores"` → `git push`

## Parte C — Desafio rápido (quem terminar antes)
- Troque os `<span>` destacados para usar `rgba` e veja a transparência sobre o fundo.
- Adicione `<textarea>` e `<select>` no formulário.
- Ative o GitHub Pages (guia, seção 7) e mande o link no grupo da turma.

## Checklist de entrega
- [ ] `index.html` com `<!DOCTYPE html>`, `lang`, `charset`, `title`
- [ ] Todas as tags fechadas e bem aninhadas
- [ ] Todos os inputs têm `label`, `id` e `name`
- [ ] CSS em arquivo externo
- [ ] Usou seletores de tag, classe, id, descendente e agrupamento
- [ ] Mínimo 3 commits com mensagens claras
- [ ] Tudo enviado ao GitHub
