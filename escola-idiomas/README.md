# Escola de Idiomas Fala Mundo — página de cursos

## Estrutura de pastas

```
escola-idiomas/
├── index.html   ← a página (HTML puro, sem CSS)
└── README.md
```

## Como abrir

Dê dois cliques em `index.html` (ou, no VS Code, botão direito → *Open with Live Server*).
Para ver a árvore: aperte **F12**, vá na aba **Elements** e abra `<body>` e `<main>`.

## Decisões de estrutura

| Bloco | Tag e id | Por quê |
|---|---|---|
| Topo | `<header id="topo">` com `h1` e `<nav id="menu-principal">` | Cabeçalho com o nome da escola (único `h1`) e o menu, que leva a cada seção |
| Cursos | `<section id="cursos">` com 3 `<article>` (`#curso-ingles`, `#curso-espanhol`, `#curso-libras`) | Cada curso se entende sozinho e poderia ir para outra página ou um folheto |
| Níveis | `<section id="niveis">` com `<dl>` | Lista de termos e definições: o nível (`dt`) e o que se aprende nele (`dd`) |
| Horários | `<section id="horarios">` com `<table>`, `<caption>` e `<th scope="col">` | São dados em linhas e colunas (curso × nível × dias × horário), e isso é tabela |
| Professores | `<section id="professores">` com um `<article id="prof-…">` por pessoa | Cada professor é um cartão independente, com nome (`h3`) e descrição |
| Perguntas frequentes | `<section id="perguntas-frequentes">` com `<details>`/`<summary>` | A pergunta fica visível e a resposta abre ao clicar, sem CSS nem JavaScript |
| Rodapé | `<footer id="rodape">` com `<address>` | `address` é a tag dos dados de contato do dono da página |

**ids:** todos em português, minúsculos, com hífen, e dizem o que o bloco é (`#horarios`, `#prof-lucia`).
São os mesmos usados nos links do menu, então cada link leva direto à sua seção.

**Metadados no `<head>`:** `charset`, `viewport` (celular), `title` descritivo, `description` (o resumo
que aparece no Google) e `author`.

## A árvore no DevTools (blocos fechados)

É assim que a página aparece na aba Elements, só abrindo `<body>`, `<main>` e as seções:

```
▼ <html lang="pt-BR">
  ▶ <head>…</head>
  ▼ <body>
    ▶ <header id="topo">…</header>
    ▼ <main id="conteudo">
      ▼ <section id="cursos">
          <h2 id="titulo-cursos">Nossos cursos</h2>
        ▶ <article id="curso-ingles">…</article>
        ▶ <article id="curso-espanhol">…</article>
        ▶ <article id="curso-libras">…</article>
      ▼ <section id="niveis">
          <h2 id="titulo-niveis">Níveis</h2>
          <p>…</p>
        ▶ <dl>…</dl>
      ▼ <section id="horarios">
          <h2 id="titulo-horarios">Horários</h2>
        ▶ <table>…</table>
      ▼ <section id="professores">
          <h2 id="titulo-professores">Equipe de professores</h2>
        ▶ <article id="prof-renata">…</article>
        ▶ <article id="prof-thiago">…</article>
        ▶ <article id="prof-lucia">…</article>
        ▶ <article id="prof-marcos">…</article>
        ▶ <article id="prof-juliana">…</article>
      ▼ <section id="perguntas-frequentes">
          <h2 id="titulo-perguntas">Perguntas frequentes</h2>
        ▶ <details>…</details>  (×5)
    ▶ <footer id="rodape">…</footer>
```

## Checklist do "Confira"

- [x] **Zero erros no validador do W3C**: testado no Nu Html Checker (o mesmo do validator.w3.org), 0 erros e 0 avisos.
- [x] **Árvore legível sem abrir o código**: nenhuma `div`, cada bloco com tag semântica e id descritivo, e nenhum id repetido.
- [x] **Um colega diz o que a página tem só pela árvore**: "uma escola com cursos de inglês, espanhol e Libras,
  uma seção de níveis, uma tabela de horários, cinco professores, cinco perguntas frequentes e um rodapé com contato".
