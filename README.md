# NubiraWeather

Next.js frontend for evaluating climatological risks ahead of an outdoor event. Anyone can run a public risk query; saving events and enabling alerts requires an account with a verified email address.

- **Production app:** [nubira-weather.vercel.app](https://nubira-weather.vercel.app)
- **Backend:** [api.nubiraweather.date](https://api.nubiraweather.date), hosted on AWS Lightsail behind Caddy · [Backend repository](https://github.com/JorgeLR0610/Nubira-server)

## Screenshots

| Explore & pick a location | Climatological risk evaluation |
| :---: | :---: |
| ![Main view with interactive map](docs/screenshots/explore.png) | ![Climatological risk evaluation results](docs/screenshots/risk-evaluation.png) |

| Account & verification | Saved events |
| :---: | :---: |
| ![Account sign-up and sign-in](docs/screenshots/account.png) | ![Saved events dashboard](docs/screenshots/events.png) |

## Production on Vercel

Next.js `/api/*` routes call FastAPI from the server side. The browser communicates only with the frontend's own origin and never contacts Lightsail directly. Configure these server-side environment variables in Vercel:

| Variable | Production value |
| --- | --- |
| `NUBIRA_API_URL` | `https://api.nubiraweather.date` |
| `NUBIRA_PUBLIC_URL` | `https://nubira-weather.vercel.app` |

`NUBIRA_PUBLIC_URL` must match `FRONTEND_URL` in the backend so request origins are validated properly and account email links point to the right web URL. If you change the frontend origin, also update `CORS_ORIGINS` in the backend. Redeploy after modifying environment variables in Vercel. Neon, Amazon SES, and Geoapify credentials are configured exclusively on the backend.

## Local Development

Requires **Node.js 22 or later** and the [backend](https://github.com/JorgeLR0610/Nubira-server#local-development) running on port `8000`. Create or edit `.env.local` in this repository with:

```dotenv
NUBIRA_API_URL=http://127.0.0.1:8000
NUBIRA_PUBLIC_URL=http://localhost:3000
```

```sh
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Use that same origin as `FRONTEND_URL` in the local backend.

### Map and Addresses

The map uses OpenStreetMap tiles. If you switch tile providers via `NEXT_PUBLIC_NUBIRA_TILE_URL`, preserve the required attribution and rebuild. `NUBIRA_GEOAPIFY_API_KEY`, configured on the backend, enables address suggestions and reverse lookup when clicking the map without moving the marker. Coordinates can still be entered manually even if Geoapify is unconfigured or tiles fail to load.

## Verification

```sh
npm run lint
npm test
npm run build
```

For browser end-to-end tests, start both the **local** frontend and API using SQLite and `MAIL_PROVIDER=file` on the backend. Point Playwright to the mailbox directory configured as `NUBIRA_MAIL_DIR` on the backend; never run E2E tests against the production API or email service:

```sh
npx playwright install chromium
NUBIRA_PUBLIC_URL=http://localhost:3000 \
  NUBIRA_E2E_MAIL_DIR=/absolute/path/to/Nubira-server/workspace/mail npm run test:e2e
```

If you already have Chrome installed, you can pass `NUBIRA_E2E_CHANNEL=chrome`.
