# Academia Tramontana

Treinamento gamificado do time comercial da Tramontana Consórcios.

- **Site:** https://academia.academiatramontana.workers.dev/ (Cloudflare Workers, publicado a cada push na `main`)
- **Login, notas e ranking:** Firebase (Authentication por e-mail/senha + Firestore)

## Estrutura
- `public/index.html`: o app inteiro (aulas, desafios, ranking geral, painel do gestor)
- `public/gestor/`: atalho para abrir com o painel do gestor
- `wrangler.jsonc`: configuração do Cloudflare
- `firestore.rules`: regras de segurança do Firestore (colar em Firestore → Regras)

## Publicação
Cada push na branch `main` publica automaticamente no Cloudflare.
