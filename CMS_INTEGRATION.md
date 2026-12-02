# Strapi CMS integration

The frontend reads published Blog and Project documents from the sibling
`portfolio_cms` Strapi 5 application. Existing portfolio projects remain as a
fallback until at least one Project is published in Strapi.

## Run locally

1. In `portfolio_cms`, copy `.env.example` to `.env`, keep the generated secret
   values, and run `npm run develop`.
2. Create the first Strapi administrator at `http://localhost:1337/admin`.
3. In `modern-portfolio`, copy `.env.example` to `.env.local` and run
   `npm run dev`.
4. Create and publish Blog and Project content in Strapi.

Strapi's native Draft & Publish state is the requested Draft/Published status.
Only published documents are returned to the website.

## Content delivery

- `/blog` is server-rendered and cached at the CDN. Search, category, featured,
  latest, and pagination are queried on the server.
- `/blog/[slug]` and `/projects/[slug]` use blocking static generation plus ISR.
- `/projects` is server-rendered and cached, with local project data as a safe
  migration fallback.
- Strapi tokens, when used, remain server-only. Never prefix
  `STRAPI_API_TOKEN` with `NEXT_PUBLIC_`.
- `robots.txt` and `sitemap.xml` are generated dynamically and include CMS
  content.

## Production deployment

The frontend now requires a Node-capable Next.js host because ISR and dynamic
CMS routes are incompatible with a static export. Deploy Strapi separately with
PostgreSQL and persistent object storage for uploads. Configure:

- Frontend: `NEXT_PUBLIC_SITE_URL`, `STRAPI_API_URL`,
  `NEXT_PUBLIC_STRAPI_URL`, optional `STRAPI_API_TOKEN`.
- CMS: `PUBLIC_URL`, `CLIENT_URLS`, database variables, strong secrets, and an
  upload provider.

For private content APIs, set `AUTO_ENABLE_PUBLIC_CONTENT_API=false` and create
a read-only Strapi API token with only Blog/Project `find` and `findOne`
permissions. Trigger on-demand revalidation from a Strapi webhook later if
content must appear immediately; otherwise the default five-minute ISR window
applies.
