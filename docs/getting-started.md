# Getting started

## Use the demo

Open the [live demo](https://ghostland-dev.github.io/configo-generator/demo/), pick a generator in the sidebar, fill in the form and click **Copy**.

## Run it locally

Requirements: Node.js 18 or newer.

```bash
git clone https://github.com/ghostland-dev/configo-generator.git
cd configo-generator
npm install
npm run dev
```

Open http://localhost:8080.

## Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Development server with hot reload |
| `npm run build` | Production build in `dist/` |
| `npm run preview` | Serve the production build |
| `npm run lint` | ESLint |

## Deploy your own copy

- **GitHub Pages**: fork the repository and enable Pages with the *GitHub Actions* source. The workflow publishes the docs at the root and the app under `/demo/`.
- **Vercel**: import the repository. `vercel.json` already rewrites every path to `index.html`.
- **Any static host**: serve `dist/`.
