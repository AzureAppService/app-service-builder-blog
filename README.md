# Fieldnotes — Astro blog starter

A compact, public journal with Markdown posts, tag archives and RSS. This standalone edition has no service dependencies: the posts and covers live in the source.

[Open the hosted demo](https://fieldnotes-blog-58cc037e.app.westus2.builderapps.dev)

## Run locally

Use Git, Node.js 24, and npm. Clone the starter and install its locked dependencies:

```sh
git clone https://github.com/AzureAppService/app-service-builder-blog.git
cd app-service-builder-blog
npm ci
```

Start the development server and open `http://127.0.0.1:4321/`:

```sh
npm run dev
```

Stop the server with Ctrl+C, then build and test:

```sh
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

1. Sign in to the [Builder portal](https://builder.appservice.azure.com/) with an Azure account allowed to create and deploy Builder apps. Use a dev/test subscription, a resource group, and a [supported region](https://builder.appservice.azure.com/docs/resources/regions/) with Node.js 24 available.
2. From the repository root, run `git archive --format=zip --output=../fieldnotes-source.zip HEAD`. This packages the committed files with `builder.yaml` at the ZIP root; commit any customizations you want included first. Don't commit `.env`, credentials, or build outputs.
3. Create an app without a GitHub connection and use **Versions → Upload ZIP and deploy** with `fieldnotes-source.zip`. See the [ZIP deployment walkthrough](https://builder.appservice.azure.com/docs/guides/deploy-zip-source/). Builder installs dependencies, builds for Node.js 24, and checks `/health` on port 8080. For a public blog, set Builder [visitor authentication](https://builder.appservice.azure.com/docs/guides/authentication/) to **Disabled** if your tenant allows public access.
4. Wait for the deployment to succeed. Copy the app's public HTTPS origin from **Overview**, save it as `SITE_URL` in **Variables**, then upload and deploy the same ZIP again from **Versions**. Open `/`, `/health`, and `/rss.xml` on the deployed app. The feed should link to posts on your deployed host.
