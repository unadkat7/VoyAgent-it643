# Deployment

Free tiers: **MongoDB Atlas** (database) and **Vercel** (frontend, backend and ai-service in one project).

`vercel.json` uses [Vercel Services](https://vercel.com/docs/services) to build the three apps into one deployment on one domain:

- `/api/*` goes to the Express backend, and every other path goes to the Next.js frontend. The browser calls the API on its own domain, so the login cookie is first-party and works in Safari, on iPhones and in Brave too.
- The FastAPI ai-service has no public route. The backend reaches it through `AI_SERVICE_URL`, which Vercel fills in through a service binding. It still checks `X-Internal-Key`, because Vercel does not authenticate calls between services.

## 1. MongoDB Atlas

1. Create a free M0 cluster and a database user. If the password was ever shared, change it first.
2. Under Network Access, allow `0.0.0.0/0`, because Vercel has no fixed outgoing IP.
3. Copy the connection string and add the database name: `mongodb+srv://USER:PASSWORD@CLUSTER/voyagent`.

## 2. Vercel

1. Import the repository. Leave **Root Directory** at the repository root, because `vercel.json` defines the services.
2. Under **Settings > Environment Variables** (Production), add the variables below. They are shared by all three services.

   | Variable | Value |
   |---|---|
   | `MONGO_DB_URI` | The Atlas URI from step 1 |
   | `JWT_SECRET` | A long random string |
   | `INTERNAL_API_KEY` | Another long random string, at least 16 characters |
   | `ADMIN_EMAILS` | Comma-separated admin emails. They can open `/admin` and are left out of usage stats. They cannot sign up publicly. |
   | `NODE_ENV` | `production` |
   | `ENVIRONMENT` | `production` |
   | `NEXT_PUBLIC_API_URL` | `/api` |
   | `GOOGLE_SITE_VERIFICATION` | Optional Google Search Console HTML tag content |
   | `GROQ_API_KEY` | Groq key (primary LLM) |
   | `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN` | Optional fallback LLM |
   | `SEARCHAPI_KEY` | Optional live Hotels and Flights |
   | `SERPAPI_KEY` | Optional SerpAPI: backup live Hotels/Flights and fare search, plus ratings, photos and map links for up to 5 Activities per Trip. Never spends past the monthly plan (250 free) |
   | `TAVILY_API_KEY` | Optional web search, so estimated flight fares follow real prices for the dates |
   | `OSRM_URL` | Optional. Road routing server; defaults to the free public OSRM server |

3. Deploy. Check that `https://<domain>/api/health` returns `{"status":"ok"}`.
4. Turn on **Analytics** in the Vercel project. The `<Analytics />` component is already in the layout.

`FRONTEND_URL` is not needed in production. The backend accepts requests from its own domain, including preview URLs.

On the Hobby plan a function may run for up to 300 seconds. The backend waits up to 120 seconds for a plan, so that fits.

## 3. After deploying

- Put the live URL at the top of `README.md`.
- Create the admin account once, from your machine, against the Atlas database. Keep the values out of git and type them only in your shell:

  ```bash
  cd backend
  MONGO_DB_URI="<atlas uri>" ADMIN_EMAILS="<admin email>" ADMIN_SEED_EMAIL="<admin email>" ADMIN_SEED_PASSWORD="<password>" npm run seed:admin
  ```

  Running it again resets the password.
- Sign in as the admin and open `/admin`. Every few days, add a row and a screenshot to `USAGE_EVIDENCE.md`.

## 4. Google Search

1. In Vercel, confirm that `voyagent-it643.vercel.app` points to the active production deployment. Check that `/`, `/robots.txt`, and `/sitemap.xml` return HTTP 200 without signing in. The production homepage must be indexable and preview deployments must return `X-Robots-Tag: noindex`.
2. In [Google Search Console](https://search.google.com/search-console/), use the URL-prefix property `https://voyagent-it643.vercel.app/`. If using HTML tag verification, set `GOOGLE_SITE_VERIFICATION` to the tag's `content` value in Vercel Production and redeploy before verifying.
3. Submit `/sitemap.xml`. Run URL Inspection on the homepage, check that the live URL is eligible for indexing, and request indexing.
4. After Google processes the homepage, confirm its indexed status and Google-selected canonical URL in URL Inspection. Use the Performance report to track homepage impressions and clicks for `voyagent` and `voyagent ai travel planner`.

## Known limits

- **Rate limits:** login, sign-up and plan limits are counted in memory, so each running copy of the backend counts on its own.
- **Nominatim:** the one-request-a-second spacing for Nominatim also applies per copy.
- **OSRM:** the public routing server is for light, fair use, so the ai-service also spaces its calls one second apart and makes at most 3 per plan. For heavier traffic, set `OSRM_URL` to your own OSRM server.
- **Timetable:** `ai-service/data/timetable.json.gz` (about 1.3 MB) ships with the ai-service and loads in about half a second on first use. It is a snapshot; rebuild it when the source feed updates.
- **Beta:** Services is in beta. If it stops working, the fallback is to run the backend and ai-service on Render with their Dockerfiles, and add a Next.js rewrite of `/api` to the backend so the cookie stays first-party.
