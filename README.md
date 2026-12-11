# Tech Content Platform

Plataforma de publicação de conteúdo técnico do Jean Meira: artigos e livros em Markdown que viram um site estático rápido, com PDF e EPUB gerados automaticamente para cada livro.

**Site:** [jeanmeira.github.io/tech](https://jeanmeira.github.io/tech) — deploy automático via GitHub Actions a cada push na branch `main`.

## Conteúdo publicado

- 📚 **Livro — [Arquitetura Fantasma](https://jeanmeira.github.io/tech/books/arquitetura-fantasma/introducao-ecos-de-decisoes-passadas/)**: guia para identificar, documentar e refatorar sistemas legados, com download em PDF e EPUB.
- 📝 **Artigo — [API Design: RESTful, GraphQL ou gRPC?](https://jeanmeira.github.io/tech/articles/api-design-rest-graphql-grpc/)**: análise pragmática das três abordagens, com casos reais e métricas de performance.
- 🔐 **Biblioteca técnica protegida** em `/library/`: catálogo privado de livros de referência, protegido por senha (veja abaixo).

## Principais características

- 🚀 **Performance**: CSS crítico inline, imagens WebP responsivas com fallback PNG, lazy loading e JavaScript diferido, mirando bons Core Web Vitals.
- 📚 **PDF e EPUB automáticos** para cada livro, com capa, índice e formatação profissional.
- 🎯 **SEO**: meta tags, Open Graph, structured data (Schema.org), sitemap e `robots.txt` gerados no build.
- 📱 **Mobile-first** e acessível (contraste WCAG AA, focus visível, HTML semântico).
- 🔐 **Biblioteca privada** com metadados criptografados no cliente (CryptoJS, AES-256), sem backend.

## Como rodar localmente

Pré-requisitos: Node.js 18+ e Git.

```bash
git clone https://github.com/jeanmeira/tech.git
cd tech

# Dependências da raiz e do build
npm install
cd build && npm install && cd ..

# Desenvolvimento com servidor local
cd build && npm run dev
# Acesse http://localhost:8001
```

Outros comandos, sempre dentro de `build/`:

```bash
npm run build        # Build de produção em ../dist
npm run build-local  # Build de desenvolvimento
npm run clean        # Limpa o dist/
```

## Como publicar conteúdo

O conteúdo vive em `content/`, em Markdown com metadados YAML. O campo `published` no `meta.yml` controla a visibilidade: `true` publica, `false` mantém como rascunho.

**Novo artigo:**

```bash
mkdir content/articles/meu-artigo/
# content/articles/meu-artigo/content.md  -> texto do artigo
# content/articles/meu-artigo/meta.yml    -> título, autor, categoria, tags, SEO
```

**Novo capítulo de livro:**

```bash
# content/books/arquitetura-fantasma/capitulo-09.md
# Depois, registre o capítulo em content/books/arquitetura-fantasma/meta.yml
```

Exemplo mínimo de `meta.yml` de artigo:

```yaml
title: "Design de APIs: REST vs GraphQL vs gRPC"
date: "2025-08-17"
published: true
author: "Jean Meira"
category: "arquitetura"
tags: ["api", "rest", "graphql", "grpc"]
```

## Arquitetura

```
tech/
├── content/    # Artigos, livros, imagens e metadados (Markdown + YAML)
├── src/        # Templates Mustache, CSS e JS do site
├── build/      # Sistema de build (build.js)
├── utils/      # Geradores de PDF e EPUB, otimizador de imagens
├── scripts/    # Criptografia dos dados da biblioteca
├── dist/       # Site gerado (não versionado, exceto dist/library/)
└── .github/    # CI/CD (GitHub Actions)
```

```mermaid
graph LR
    A[Markdown] --> B[Build]
    B --> C[HTML]
    B --> D[PDF]
    B --> E[EPUB]
    C --> F[GitHub Pages]
    D --> F
    E --> F
```

O build (`build/build.js`, classe `SiteBuilder`) otimiza as imagens com Sharp (WebP em vários tamanhos), carrega só o conteúdo com `published: true`, gera as páginas com templates Mustache, cria os downloads em PDF (PDFKit) e EPUB, e produz sitemap e `robots.txt`.

## Biblioteca técnica protegida

A área `/library/` exibe um catálogo de livros de referência atrás de uma senha única. Os metadados reais nunca são versionados: só o arquivo criptografado `dist/library/books-data.enc` e a página `dist/library/index.html` vão para o Git. A senha fica em `.library-config`, também fora do versionamento.

> ⚠️ É uma proteção client-side, adequada para um site estático pessoal. Não substitui autenticação server-side e não tem rate limiting.

O passo a passo completo (configuração, build, troca de senha e manutenção) está em [content/library/README.md](content/library/README.md).

## Deploy

Push na branch `main` dispara o workflow [Deploy to GitHub Pages](.github/workflows/deploy.yml): Node.js 18, instalação das dependências da raiz e de `build/`, build de produção e publicação de `./dist` no GitHub Pages.

## Dependências

| Onde | Pacotes |
| --- | --- |
| Raiz | `pdfkit`, `archiver` (e, em desenvolvimento, `sharp`, `crypto-js`, `fs-extra`, `staticrypt`) |
| `build/` | `marked`, `js-yaml`, `mustache`, `fs-extra`, `pdfkit`, `archiver` (e, em desenvolvimento, `clean-css`, `terser`) |

## Licença

Apache 2.0. Veja o arquivo [LICENSE](LICENSE).

## Autor

**Jean Meira** — [@jeanmeira](https://github.com/jeanmeira) · [jeanmeira.github.io/tech](https://jeanmeira.github.io/tech)
