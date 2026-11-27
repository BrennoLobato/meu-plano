# Meu Plano – dashboard de emagrecimento (PWA)

Arquivos: `index.html` (app inteiro), `manifest.json`, `sw.js` (offline), ícones PNG.
Nenhum dado pessoal fica no código. Na primeira abertura, importe seu arquivo `meus-dados.json` (não suba esse arquivo para cá).
Os dados ficam no `localStorage` do aparelho — exporte backup (JSON) toda semana em ⚙︎ Configurações.

## Publicar no GitHub Pages
1. Crie um repositório (ex.: `meu-plano`) em github.com → New repository (público, para o Pages gratuito; os dados NÃO vão para o GitHub, ficam só no celular).
2. "Add file → Upload files" e envie todos os arquivos desta pasta (na raiz). Commit.
3. Settings → Pages → Source: "Deploy from a branch" → Branch `main` / pasta `/ (root)` → Save.
4. Em 1–2 min o app estará em `https://SEU-USUARIO.github.io/meu-plano/`.
5. No iPhone: abra o link no **Safari** → botão Compartilhar → "Adicionar à Tela de Início".
   Abra uma vez com internet para o modo offline ficar pronto.

## Atualizar o app
Envie o novo `index.html` e, em `sw.js`, troque `meu-plano-v1` por `meu-plano-v2` (força atualização do cache).
Feche e reabra o app duas vezes para pegar a versão nova. Os dados não são apagados.
