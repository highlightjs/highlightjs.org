# highlightjs.org

Welcome to the second iteration of our beloved highlightjs.org website! This is a standard [Next.js](https://nextjs.org/) website with server-side functionality.

## Development

This website requires the highlight.js repo to be cloned and a few extra things to be built, such as an inventory of all the languages and themes that are supported.

```bash
npm install

# Download and build any dependencies (e.g. source of hljs)
npm run build

# Server on localhost:3000
npm run dev
```

## Download a custom build (API v2)

The [download page](https://highlightjs.org/download) sends a `POST` request to `/api/download`. Set `languages` to an array of language IDs from `hljs.listLanguages()`:

```bash
curl --fail https://highlightjs.org/api/download \
  --header 'Content-Type: application/json' \
  --data '{"api": 2, "languages": ["javascript", "python"]}' \
  --output highlight.zip
```

Extract `highlight.zip` and load either `highlight.js` or `highlight.min.js` from the archive root with a `<script>` tag. Both files include the selected languages.

## Production

The production version of this website is hosted on Heroku since server-side functionality was needed to support our custom build functionality.

```bash
npm install
npm run build
npm start
```
