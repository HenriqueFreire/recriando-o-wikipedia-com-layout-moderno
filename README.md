# Recriando o Wikipedia com Layout Moderno — WebPédia

Projeto prático desenvolvido para o desafio **Recriando o Wikipedia com Layout Moderno**, da Formação **HTML Web Developer** (DIO).

O site implementa uma mini enciclopédia (**WebPédia**) sobre tecnologias fundamentais da web (**HTML5**, **CSS3** e **JavaScript**), priorizando **HTML semântico**, **acessibilidade** e um layout moderno em 3 colunas com CSS Grid.

## Estrutura do projeto

- `index.html` — artigo principal sobre **HTML5** (diagrama, citação com `cite`, tabela de evolução e FAQ com `<details>`/`<summary>`).
- `css.html` — artigo sobre **CSS3** e layouts modernos (Flexbox vs CSS Grid).
- `javascript.html` — artigo sobre **JavaScript** e manipulação do DOM.
- `assets/css/style.css` — layout responsivo em 3 colunas (menu lateral, artigo principal e âncoras).
- `assets/images/` — logotipo e diagrama vetoriais em SVG para carregamento leve e offline.

## Melhorias de semântica e acessibilidade aplicadas

- Regiões semânticas: `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>` e `<footer>`.
- Link de salto para teclado (*skip link*): `Ir para o conteúdo principal`.
- Rótulos descritivos com `aria-label` e página ativa indicada por `aria-current="page"`.
- Textos alternativos (`alt`) em todas as imagens e legendas semânticas com `<figure>` + `<figcaption>`.
- `<time datetime="...">`, `<blockquote cite="...">`, `<meta name="description">` e hierarquia lógica de títulos (`<h1>` → `<h2>`).

## Como visualizar

Abra `index.html` diretamente no navegador (ou utilize uma extensão como *Live Server*).
