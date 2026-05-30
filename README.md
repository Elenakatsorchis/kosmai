# KOSMAI Site

Site institucional e experiência comercial interativa para a KOSMAI.

## Como editar textos

Os textos principais estão em `src/data`:

- `brand.js`: marca, contatos, links, paleta e asset principal.
- `homeContent.js`: hero, manifesto, desafio, jornadas, conhecimento, EKSD e CTA final.
- `methodData.js`: etapas do Método KOSMAI.
- `ecosystemData.js`: matriz de públicos, trilhas, resultados, formatos e fontes.
- `differentiatorsData.js`: diferenciais KOSMAI.
- `futureData.js`: módulos previstos para expansão futura.

## Como trocar o visual principal

O visual principal da home está em `public/images/kosmai-hero-identity.png`.

Para trocar a imagem, substitua esse arquivo ou ajuste o caminho em `src/data/brand.js`.

O logo KOSMAI aplicado no topo está em `public/logos/kosmai-logo.svg`, com ícone em `public/logos/kosmai-icon.svg`.

O logo EKSD usado no endosso está em `public/logos/eksd-logo.jpg`.

## Como visualizar localmente

Abra o projeto em um servidor local simples. O site usa módulos JavaScript modernos, então é melhor acessá-lo por `http://localhost` em vez de abrir o `index.html` diretamente.

## Como publicar

O projeto está preparado para publicação na Vercel. Veja o arquivo `DEPLOY_VERCEL.md`.
