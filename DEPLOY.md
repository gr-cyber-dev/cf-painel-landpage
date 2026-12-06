# Publicar no Cloudflare Pages

Este repositório é um site estático pronto (`index.html` + `img/` + `video/`), sem build nenhum.

## Opção A — conectar o repositório Git (recomendado, fica automático)

Como o código já está em `github.com/gr-cyber-dev/cf-painel-landpage`, o jeito mais simples é ligar o Pages direto nele: todo novo push no `main` publica sozinho.

1. https://dash.cloudflare.com → **Workers & Pages** → **Create application** → aba **Pages** → **Connect to Git**.
2. Autorize o GitHub (se ainda não autorizou) e escolha o repositório **gr-cyber-dev/cf-painel-landpage**.
3. Configuração do build:
   - **Framework preset**: None
   - **Build command**: (deixe em branco)
   - **Build output directory**: `/`
4. **Save and Deploy**. Em ~1 minuto você tem uma URL `*.pages.dev`.
5. Domínio próprio: no projeto criado, vá em **Custom domains → Set up a custom domain** e adicione:
   ```
   cf-waf-painel.gr-cyber.dev
   ```
   Se `gr-cyber.dev` já está na mesma conta Cloudflare, o DNS é configurado automaticamente (CNAME para o projeto Pages). Se o domínio estiver em outra conta/provedor, crie manualmente um registro:
   ```
   CNAME   cf-waf-painel   <nome-do-projeto>.pages.dev
   ```

## Opção B — upload direto (sem Git), pelo terminal

```bash
git clone https://github.com/gr-cyber-dev/cf-painel-landpage.git
cd cf-painel-landpage
npx wrangler pages deploy . --project-name=cf-waf-painel
```

Depois, igual à opção A: **Custom domains** → adicionar `cf-waf-painel.gr-cyber.dev`.

## Notas

- `img/gr-cyber-logo.png` já é o logotipo real, usado no rodapé com link para gr-cyber.dev.
- `video/painel-waf-demo-full.mp4` é o vídeo original em qualidade cheia (17 MB).
- Nada aqui depende do Worker do painel — é uma página estática independente, só para explicar o projeto.
