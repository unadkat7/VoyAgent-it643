# Usage evidence

The project ceiling of 10 needs proof that people outside the team used the live app. This file collects that proof. Fill it in only with real numbers; nothing here is estimated.

## Sources

| Source | Where to read it | What it shows |
|---|---|---|
| Admin page (main source) | [Live admin dashboard](https://voyagent-it643.vercel.app/admin), signed in as the admin account | Outside accounts, daily visitors and sign-ups, conversion funnel, 7×24 activity heatmap, TripMap & product interactions, Travel & INR budget intelligence, retention cohorts, countries, devices, the masked user list, recent Events, the feedback log, the most viewed Share links, plus one-click CSV/JSON/Markdown export |
| Vercel Analytics | Vercel project > Analytics | Page views and unique visitors, with no cookies; a second source next to our own Events |
| Stats API (admin only) | `GET /api/stats`, `/api/stats/users`, `/api/stats/activity?days=30`, `/api/stats/trips?days=30`, `/api/stats/feedback`, `/api/stats/retention?weeks=8` | The same data as the admin page, as JSON |

Admin accounts are left out of every number. Team members who sign up with their own email are counted, so use the admin account for demos.

## Snapshots

Add one row each time you check, and save a screenshot of the admin page in `docs/evidence/` with the date in the file name.

| Date | Visitors, 7 days | Outside accounts | Planned Trips | Feedback (count / avg) | Top countries | Screenshot |
|---|---|---|---|---|---|---|
| 2026-12-06 | 17 | 20 | 20 | 2 / 3 out of 5 | India (48), United States (11), Canada (3) | [Admin overview](docs/evidence/2026-12-06-admin.png) |

The dashboard synced at 4:08 p.m. IST. The 30-day view showed 62 unique visitors and 284 page views. The country counts use the same 30-day view. Account, planned trip, and feedback totals are cumulative.

## User list (masked)

All 20 rows shown in the admin dashboard on 2026-12-06. Emails use the dashboard's masking.

| Joined | User | Trips (planned) | Location | Device |
|---|---|---|---|---|
| 2026-12-05 | `ag***@gmail.com` | 1 | Ahmedabad, IN | Desktop · Windows · Chrome |
| 2026-12-04 | `go***@gmail.com` | 1 | Mumbai, IN | Mobile · Android · Chrome |
| 2026-11-29 | `20***@dau.ac.in` | 1 | Ahmedabad, IN | Mobile · Android · Chrome |
| 2026-11-25 | `wi***@gmail.com` | 1 | Jūnāgadh, IN | Mobile · iOS · Mobile Safari |
| 2026-11-25 | `na***@gmail.com` | 0 | Kitchener, CA | Mobile · iOS · Chrome |
| 2026-11-24 | `pa***@gmail.com` | 0 | Ahmedabad, IN | Mobile · iOS · Mobile Safari |
| 2026-11-24 | `ni***@gmail.com` | 1 | Vadodara, IN | Mobile · iOS · Mobile Safari |
| 2026-11-24 | `ra***@gmail.com` | 1 | Ahmedabad, IN | Mobile · Android · Chrome |
| 2026-11-24 | `ha***@gmail.com` | 2 | Ahmedabad, IN | Mobile · iOS · Chrome |
| 2026-11-24 | `je***@gmail.com` | 1 | Ahmedabad, IN | Mobile · Android · Chrome |
| 2026-11-24 | `ka***@gmail.com` | 1 | Ahmedabad, IN | Mobile · iOS · Mobile Safari |
| 2026-11-24 | `vi***@iite.indusuni.ac.in` | 0 | Ahmedabad, IN | Mobile · iOS · Mobile Safari |
| 2026-11-24 | `hi***@gmail.com` | 0 | Ahmedabad, IN | Mobile · Android · Chrome |
| 2026-11-24 | `yo***@example.com` | 3 | Ahmedabad, IN | Mobile · Android · Samsung Internet |
| 2026-11-24 | `ma***@gmail.com` | 0 | Jodhpur, IN | Mobile · Android · Chrome |
| 2026-11-24 | `hp***@gmail.com` | 0 | Ahmedabad, IN | Desktop · Windows · Chrome |
| 2026-11-24 | `ex***@gmail.com` | 1 | Ahmedabad, IN | Desktop · Windows · Chrome |
| 2026-11-24 | `je***@gmail.com` | 2 | Ahmedabad, IN | Mobile · Android · Chrome |
| 2026-11-24 | `un***@gmail.com` | 1 | Ahmedabad, IN | Mobile · Android · Chrome |
| 2026-11-23 | `su***@gmail.com` | 3 | Ahmedabad, IN | Mobile · Android · Chrome |

## Feedback log

Both entries shown in the admin dashboard on 2026-12-06.

| Date | Rating | Message |
|---|---|---|
| 2026-11-24 | 1 out of 5 | Not good |
| 2026-11-24 | 5 out of 5 | No comment submitted |
