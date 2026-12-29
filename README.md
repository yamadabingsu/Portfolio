# Portfolio (Astro)

## Run on your computer
```
npm install
npm run dev
```
Open the address it prints (usually http://localhost:4321).

## Add or edit a project
Each project is one Markdown file in `src/pages/projects/`. Copy `mutelook.md`, change the text at the top (between the `---` lines) and the content below.
Projects appear on the home page by the `order` number.

## Add images
Put image files in `public/images/`, then in a Markdown file write:
```
![Description of the image](/images/site-map.png)
```
Replace the grey `<div class="ph">...</div>` boxes with these.

## Publish
Push to GitHub, then import the repo in Vercel. Vercel redeploys every time you push.
