# Frontend

React single-page app built with Vite.

## Development

From `frontend/`:

```sh
npm ci
npm start
```

Open http://localhost:5173/. The project root's `mise.toml` pins Node.js.

## Build and test

```sh
npm run build
npm test
```

The build writes static assets to `dist/`. `npm run test:watch` runs tests in
watch mode. `docker build -t eldermael/frontend .` produces the Nginx image.
The current Helmfile only deploys the API, not this frontend.
