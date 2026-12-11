# Europe Trip 2027

A single-page, static trip planner for Marc's late-July 2027 trip (2 adults from STL).
It offers **two plans** built around the Tomorrowland Montagoe Ensuite 2P package:

| Plan | Link | Route |
| --- | --- | --- |
| A · Tomorrowland + Ireland | `#ireland` | STL → Brussels (Tomorrowland, Boom) → Dublin → STL |
| B · Tomorrowland + Denmark | `#denmark` | STL → Brussels (Tomorrowland, Boom) → Copenhagen → STL |

Live site: https://cram120591-design.github.io/europe-trip-2027/ (GitHub Pages, served from `main`).

## How it works

- `index.html` is the whole site: markup, CSS and JavaScript. There is no build step.
- The plan switcher at the top selects a plan. The choice is deep-linkable through the URL hash
  (`#ireland` / `#denmark`) and remembered in `localStorage` (`tripPlan`). Picks made in the
  plan builder are saved per plan (`tripSel2:<plan>`).
- Each plan has its own overview, price guide, itinerary, links and plan builder.
- Prices are estimates for two travelers unless marked **Live** with a date. Fares that are not
  priced yet are shown as **pending** and left out of the itemized total. Euro prices use €1 ≈ $1.10.
- Nothing is booked; this is research only.

## Data in `index.html`

| Constant | Contents |
| --- | --- |
| `PLANS` | The two plans: route, dates, caveats, option groups, itinerary, link filters. |
| `T`, `ACC` | Researched options (flights, trains, hotels, food, Tomorrowland tickets). |
| `C3` | Third-country research. Only the Ireland entry is used by the plans; the other entries (Norway, Sweden, Iceland, Scotland, Finland, Germany) are kept as reference. |
| `D` | Place cards and trusted links. |

Large data constants hold base64 images and are single-line JSON; edit them with a script
(parse with `json.JSONDecoder().raw_decode`, write back with `json.dumps`) rather than by hand.

## Files

- `index.html`: the site
- `img/`: photos (credits are listed at the bottom of the page)
- `robots.txt`: asks search engines not to index the site
