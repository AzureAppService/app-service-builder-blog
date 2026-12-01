# Fieldnotes — Astro blog starter

A compact, public journal with Markdown posts, tag archives and RSS. This standalone edition has no service dependencies: the posts and covers live in the source.

[Open the hosted demo](https://fieldnotes-blog-58cc037e.app.westus2.builderapps.dev)

## Run locally

Use Node.js 24 and npm.

```sh
npm ci
npm run dev
npm run lint
npm run build
npm test
```

`npm test` exercises the built server over HTTP. After building, `HOST=0.0.0.0 PORT=8080 npm start` runs the production output.

## Make it yours

- Change the name, homepage headline and short descriptions in `src/site.ts`. Use `src/styles/global.css` to change the palette and type.
- Add or replace files in `src/content/posts/`. The filename becomes the post URL. Use `YYYY-MM-DD` dates, lowercase hyphenated tags and `draft: true` to keep unfinished posts out of the blog and feed. See the included entries for the available frontmatter.
- Put covers in `public/images/` and set `cover.file` and `cover.alt` in frontmatter. Posts don't need a cover. The example uses a 3:2 image.
- Set `SITE_URL` to your public HTTPS origin as a runtime variable when deploying; RSS uses it for absolute links. Without it, the feed falls back to the local origin for development.

## Deploy on App Service Builder

Use the [Builder ZIP or local source flow](https://builder.appservice.azure.com/docs/guides/deploy-zip-source/), or connect your new repository. Keep `builder.yaml` at the source root, and exclude `node_modules`, `dist`, `.astro` and `.env` from ZIP uploads. Builder installs dependencies, builds for Node.js 24 and checks `/health` on port 8080. Set Builder [visitor authentication](https://builder.appservice.azure.com/docs/guides/authentication/) to **Disabled** for this public blog. Once Builder reports the public URL, save it as `SITE_URL` and deploy again to publish a feed with public links.
