# Publicar no Cloudflare Pages

Esta pasta é um site estático pronto (`index.html` + `img/` + `video/`), sem build nenhum — é só subir como está.

## Opção A — pelo dashboard (mais simples, sem precisar de terminal)

1. Acesse https://dash.cloudflare.com → **Workers & Pages** → **Create application** → aba **Pages** → **Upload assets**.
2. Dê um nome ao projeto (ex. `painel-cloudflare-landing`).
3. Arraste esta pasta inteira (ou o .zip extraído) na área de upload.
4. Clique em **Deploy site**. Em poucos segundos você recebe uma URL `*.pages.dev`.
5. Se quiser um domínio seu (ex. `painel.gr-cyber.dev` ou outro subdomínio), vá em **Custom domains** no projeto criado e aponte o CNAME.

## Opção B — pelo terminal, com Wrangler

No seu Mac, dentro desta pasta:

```bash
npx wrangler pages deploy . --project-name=painel-cloudflare-landing
```

Na primeira vez ele pede login (`wrangler login`), que abre o navegador — nenhum token passa pelo terminal.

## Sobre o vídeo

`video/painel-waf-demo-full.mp4` é o original em qualidade cheia (17 MB) — sem limite de peso de artifact aqui, então usei essa versão em vez da compactada do protótipo.

Nada aqui depende do Worker do painel — é uma página estática independente, só para explicar o projeto.
