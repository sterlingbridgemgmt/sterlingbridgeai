# Sterling Bridge AI — Website

A responsive, static website for Sterling Bridge AI. Built with plain HTML, CSS and a small amount of vanilla JavaScript. There is no framework, build process, backend, database, paid library or required API.

## Project files

```text
sterling-bridge-ai-site/
├── index.html
├── styles.css
├── script.js
├── privacy.html
├── terms.html
├── assets/
│   └── favicon.svg
└── README.md
```

`index.html` is at the project root, as required for a static-site deployment.

## Before publishing — important edits

1. **Replace the business email placeholder.** Search the project for `YOUR_BUSINESS_EMAIL@example.com` and replace every occurrence with an email address that you control and monitor. It appears on the homepage as a mail link and should be updated there before publishing.
2. **Complete the legal page placeholders.** In `privacy.html` and `terms.html`, replace `ADD THE PUBLICATION DATE` and `ADD YOUR BUSINESS EMAIL ADDRESS BEFORE PUBLISHING` with the correct details.
3. **Review the legal pages.** The policies are a practical starting point, not legal advice. Confirm they accurately describe the tools, providers, data flows and contractual terms actually used in your work. Consider having them reviewed by a qualified legal professional before publication.
4. **Check the demonstration.** The YouTube link is set to `https://youtu.be/mxYVQXEqsCU`. The page clearly identifies the example as a demonstration built around a fictional solar business, not a customer deployment.
5. **Check the service descriptions.** The site describes solutions that may be scoped and configured; it does not claim a client portfolio, customer results, registrations, certifications or an established team. WhatsApp automation is not advertised as an available completed service.

The current site does not contain a contact form, analytics integration or advertising trackers. Do not add any such feature without updating the privacy disclosures and implementation accordingly.

## Deploy free with Cloudflare Pages Direct Upload

Cloudflare Pages Direct Upload accepts a ZIP file or a folder of static assets. This project needs no build command.

1. Extract the ZIP on your computer if you prefer uploading a folder. Alternatively, upload the ZIP file as-is. The ZIP is packaged with `index.html` and the other site files directly at the archive root (not nested inside an extra folder).
2. Sign in to the [Cloudflare dashboard](https://dash.cloudflare.com/).
3. Open **Workers & Pages**.
4. Choose **Create application** / **Get started**, then select the **Drag and drop** or **Direct Upload** option for Pages. The exact labels can vary as the dashboard changes.
5. Enter a project name, for example `sterling-bridge-ai`. The resulting address will be `https://PROJECT-NAME.pages.dev` if that name is available.
6. Drag the ZIP file or the extracted project folder into the upload area. If uploading a folder, select the folder that contains `index.html` directly — do not select a parent folder that contains another nested project folder.
7. Select **Deploy site** (or the dashboard's equivalent deploy button).
8. When deployment completes, open the generated `pages.dev` URL and test the homepage, navigation, demonstration link, privacy page and terms page.

**No build settings are needed:** there is no framework preset, build command or build output directory. The uploaded files themselves are the site.

Cloudflare's current Direct Upload guide: <https://developers.cloudflare.com/pages/get-started/direct-upload/>.

### Updating the website later

Edit the files locally, then create a new deployment for the same Pages project using the dashboard's **Create a new deployment** flow and upload the updated ZIP or folder. Keep `index.html` at the root of every upload.

### Important Cloudflare note

Cloudflare currently documents that a Pages project created with Direct Upload cannot later be converted to Git integration. Choose Direct Upload for this project if you are happy to continue deploying by manually uploading updated files. See Cloudflare's Direct Upload documentation for current limitations and dashboard instructions.

## Local preview

You can open `index.html` directly in a browser to inspect the static pages. For a more server-like local preview, run a simple local static server from this folder, such as Python's built-in server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. Python is only for local preview; it is not required to deploy the site.

## Notes

- The site uses local HTML, CSS, JavaScript and SVG assets. Typography uses system sans-serif fonts, so no external font service is required.
- The website is static. Email links open the visitor's configured email application; no form submissions are collected by this website.
- The legal pages intentionally contain clearly marked placeholders that must be completed before publication.
