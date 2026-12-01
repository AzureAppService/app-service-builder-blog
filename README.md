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

Install the [latest Builder CLI](https://builder.appservice.azure.com/docs/quickstarts/builder-cli/#install-the-cli). Use Bash and `unzip` for the commands below. You need a dev/test Azure subscription, an existing resource group, and permission to create and deploy a Builder app in a [supported region](https://builder.appservice.azure.com/docs/resources/regions/) with Node.js 24.

From the clone, commit any customizations you want to deploy. Don't commit `.env`, credentials, or build outputs. Use the [prepared-manifest CLI flow](https://builder.appservice.azure.com/docs/guides/deploy-zip-source/#deploy-the-zip): extract the manifest from the archive so the separate upload has exactly the same bytes as the root `builder.yaml`. ZIP-only uploads are not ready for use in the shared preview.

Choose an unused app name in the target resource group. Run the commands as one block: deployment only runs if app creation and packaging succeed.

```sh
SUBSCRIPTION='<your Azure subscription ID>'
RG='<existing dev/test resource group>'
APP='<your Builder app name>'
REGION='westus2'
ZIP='../fieldnotes-source.zip'
MANIFEST='../fieldnotes-source.builder.yaml'

builder login &&
builder app create --name "$APP" --subscription "$SUBSCRIPTION" \
  --resource-group "$RG" --location "$REGION" --json &&
git archive --format=zip --output="$ZIP" HEAD &&
unzip -p "$ZIP" builder.yaml > "$MANIFEST" &&
builder app deploy --name "$APP" --subscription "$SUBSCRIPTION" \
  --resource-group "$RG" --source-archive "$ZIP" --manifest "$MANIFEST" --json
```

Wait for `Succeeded`. Builder installs dependencies, builds for Node.js 24, and checks `/health` on port 8080. Open the app in the [Builder portal](https://builder.appservice.azure.com/) with the same Azure account. For a public blog, set [visitor authentication](https://builder.appservice.azure.com/docs/guides/authentication/) to **Disabled** if your tenant allows public access.

Copy the app's public HTTPS origin from **Overview**, save it as `SITE_URL` in **Variables**, and [deploy the saved configuration](https://builder.appservice.azure.com/docs/guides/deploy-zip-source/#deploy-configuration-changes) with **Save and deploy** or this command:

```sh
builder app deploy --name "$APP" --subscription "$SUBSCRIPTION" \
  --resource-group "$RG" --active-source
```

This rebuilds the active ZIP with the new setting. If Builder reports `AppVersionSourceUploadRequired`, confirm the app name and resource group, then rerun only the `builder app deploy` command above that includes both `--source-archive` and `--manifest`. Once the new deployment succeeds, open `/`, `/health`, and `/rss.xml` on the deployed app. The feed should link to posts on your deployed host.
