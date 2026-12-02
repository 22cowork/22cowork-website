# 22cowork.pt — site

Site de marketing do 22cowork. Astro estático, só em inglês, servido em Docker no Mini PC
através de Cloudflare Tunnel. **Este repositório é público.**

## Publicar

`npm run build` sem erros → commit → `git push origin main`. Um cron no servidor publica em
~10 minutos. Não é preciso SSH nem purge. Ao substituir um ficheiro estático, usar um **nome
novo** (a Cloudflare guarda em cache).

## Regras

- Repo público: fazer stage de ficheiros com nome, nunca `git add -A`. Nada de segredos,
  notas internas ou dados de leads.
- Preservar a identidade visual (acento #335C4A; Fraunces só em H1/manifesto, Inter, IBM Plex
  Mono). Mexer em espaçamento e organização, não na identidade. O título "máquina de escrever" fica.
- Copy: seguir o Language Bank (`~/Documents/02 22Cowork - Marketing/02 Strategy & Plans/`);
  sem travessões; o ginásio é o **Fitness Up, negócio separado**; 35 min de Lisboa.
- GA4 e Meta Pixel só depois de consentimento (`Consent.astro`). Formulários fazem POST para
  o webhook do Make; testar sem sujar o CRM (stub do `fetch`).
- Cada artigo novo: um H1, meta description, canonical, Article schema, entrada no blog e
  no `public/sitemap.xml` (manual).
- `README.md`, `DEPLOYMENT.md` e `MINIPC_SETUP.md` descrevem uma versão antiga (Caddy,
  GitHub Actions). O deploy real está acima.

## Contexto

Estado, pendentes e decisões: `../22cowork-ai-os/knowledge/technology/websites.md`,
`../22cowork-ai-os/knowledge/marketing/lead-generation.md` e
`../22cowork-ai-os/knowledge/projects/handoffs/website-and-leads.md`.
