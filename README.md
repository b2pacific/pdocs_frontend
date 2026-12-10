# PDocs frontend

A collaborative document editor built with React, [Slate](https://docs.slatejs.org/) and Socket.IO. It talks to the [pdocs_backend](https://github.com/b2pacific/pdocs_backend) server; the backend URL is set in `src/url.js`.

Built with [Vite](https://vite.dev/).

## Scripts

- `npm start`: start the dev server at http://localhost:5173.
- `npm run build`: build the app into `build/`. `public/_redirects` is copied in, so client-side routes work on Netlify.
- `npm run preview`: serve the production build locally.
