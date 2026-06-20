# Deploy Vercel

Esta pasta e uma copia limpa do site/funil para subir na Vercel.

## Como usar

1. Suba esta pasta para um repositorio GitHub.
2. Na Vercel, importe o repositorio.
3. Use estas configuracoes:

```txt
Framework: Next.js
Build command: npm run build
Install command: npm install
Output: automatico da Vercel
```

## Links de pagamento

Antes de publicar definitivo, edite:

```txt
src/config/checkoutLinks.ts
```

Cole os links reais nos campos vazios.

## Nao enviar manualmente

```txt
node_modules/
.next/
.env
logs
prints temporarios
```
