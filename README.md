# Sociopedia frontend

The React client brings together a home feed, profile pages, friend controls and notifications. Vite serves the app during development. The browser talks to the Sociopedia API for account and post data and uploads profile pictures directly to ImgBB.

[Backend](https://github.com/Aryan-Dahiya-23/sociopedia-backend) · [Full-stack project](https://github.com/Aryan-Dahiya-23/sociopedia)

## Run locally

Start the backend on port 4000. Its default CORS setting allows the deployed site. Follow the backend README to allow `http://localhost:3000` in development.

Create `.env.local` beside `package.json`. Use a dedicated ImgBB development key. Both Vite variables are visible in browser code.

```dotenv
VITE_URL=http://localhost:4000
VITE_BB_SECRET_KEY=
```

With Node.js and npm installed, run the following from the root.

```sh
npm ci
npm run dev -- --port 3000 --strictPort
```

Open [signup](http://localhost:3000/signup) with a test image ready. Restart Vite after changing either variable. See [Check signup and social interactions](docs/browser-checks.md) to check the integration with two accounts.

## Find the code

[App.jsx](src/App.jsx) maps routes to [pages](src/pages). The [components directory](src/components) contains the sign-in forms, profile controls and post actions.

Use `npm run lint` to check the source and `npm run build` to produce `dist/`. To serve that build locally, stop the dev server and run `npm run preview -- --port 3000 --strictPort` so the browser origin stays the same.
