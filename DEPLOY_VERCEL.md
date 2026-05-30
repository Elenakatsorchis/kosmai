# Publicar o site KOSMAI na Vercel

Este projeto está pronto para publicação como site estático na Vercel. Não precisa de backend, banco de dados nem build complexo.

## Arquivos que entram no deploy

Envie a pasta do projeto com estes itens:

- `index.html`
- `src/`
- `public/`
- `vercel.json`
- `.vercelignore`
- `README.md`

A pasta `qa/` não precisa subir. Ela contém apenas imagens de conferência visual.

## Configuração na Vercel

Ao criar o projeto na Vercel:

- Framework Preset: `Other`
- Build Command: deixe vazio
- Output Directory: `.`
- Install Command: deixe vazio

Depois, clique em `Deploy`.

## Depois de editar textos ou imagens

Os textos ficam em `src/data/`.

Se alterar CSS, JavaScript, textos ou imagens, atualize também o sufixo de versão usado em:

- `index.html`
- `src/main.js`
- `src/components/siteSections.js`

Exemplo: trocar `20260530-vercel-ready` por uma nova versão, como `20260531-ajuste-textos`.

Isso evita que o navegador mantenha uma versão antiga em cache.
