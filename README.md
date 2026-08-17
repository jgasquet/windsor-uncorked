# Windsor Uncorked — GetNth deployment for Windsor, CA

Prototype built for **getnth.com/windsorca**, prepared to present to the Windsor Chamber of
Commerce and Visitors Center. Reskinned from the `neworleanschef.com` proof-of-concept using
Northern California wine-country branding, terminology, and Windsor-specific data.

## What's in this folder

- `index.html` — the complete, self-contained prototype (all CSS/JS inline, no build step).
  Open it directly in a browser, or deploy as-is.
- `data/restaurants.json` — the 63 verified Windsor venues shown in the Guide section
  (restaurants, wineries, breweries/cideries/distilleries, markets, lodging, and other
  visitor-facing businesses), exported for reuse in a real backend/CMS.
- `data/events.json` — the Windsor events calendar entries shown on the page.
- `data/smart-schedule.json` — sample Windsor SMART station departure times used in the demo.

## Deploying to getnth.com/windsorca

This is a static site with no server dependency, so any of these work:

1. **Subpath on existing getnth.com host:** drop the contents of this folder into a
   `/windsorca` directory on whatever serves getnth.com (e.g. `public/windsorca/` on Vercel/
   Netlify, or `/var/www/getnth.com/windsorca/` on a traditional server). The page uses only
   relative-safe absolute anchors (`#section`), so it works unmodified at that subpath.
2. **Netlify/Vercel:** create a redirect/rewrite rule routing `getnth.com/windsorca/*` to this
   folder, or deploy it as its own project and mount it at that path via a reverse proxy.
3. **Quick share link:** `index.html` can also be hosted as a single file on any static file
   host (S3 + CloudFront, GitHub Pages, etc.) if you want a preview link before wiring up the
   subpath.

No environment variables, database, or build step are required for this prototype. Wiring the
"Auto-balance," "Crew Compatibility," and "Chamber Dashboard" widgets to live data means
swapping the inline `restaurants` / `events` / `dashBars` arrays in `index.html` for calls to
your reservations backend — the JSON exports in `data/` show the target shape.

## Data sourcing & accuracy note

Windsor didn't have an accurate, Windsor-specific business directory before this build — Field
Guide to America's existing national coverage includes listings that are closed or mislocated,
and there is no prior Windsor Uncorked deployment this build updates from. Every business below
was independently sourced and verified from scratch rather than inherited from an existing
dataset. This build covers all 63 restaurants, wineries, breweries/cideries/distilleries,
markets, lodging, and visitor-facing businesses that could be verified as physically located in
Windsor, CA — verified in August 2026 against:

- The Windsor Chamber of Commerce's own business directory (business.windsorchamber.com),
  including its Restaurants/Food/Beverages and Wineries/Vineyards/Brewery/Spirits categories
- Windsor Chamber of Commerce & Visitors Center (windsorchamber.com)
- Town of Windsor official site (townofwindsor.ca.gov)
- Sonoma County Tourism (sonomacounty.com) and Discover Windsor (discoverwindsor.com)
- Aggregated current listings cross-checked for name, address, and cuisine

A number of Windsor Chamber member businesses were deliberately excluded because their
verified address places them in a neighboring town (e.g., Healdsburg or Geyserville) rather
than Windsor itself — chamber membership isn't the same as a Windsor location, and mixing the
two would reintroduce the exact "wrong location" problem this rebuild set out to fix. A
handful of chamber-listed businesses (e.g., Crumbl, Nothing Bundt Cakes) were left out because
their Windsor street address couldn't be confirmed from available sources; they're good
candidates to add once confirmed.

SMART train times, fares, and the Windsor Station address (8900 Windsor Road) were pulled from
sonomamarintrain.org's schedule effective April 12, 2026. Sample departures are shown in the
demo; production should link the live real-time feed.

Event dates were only included with specific dates where a primary source confirmed them
(e.g., Summer Nights on the Green, Thursdays 6–8 PM, June 4–Aug 27, 2026). Annual events
without a confirmed 2026 date are labeled "date TBA" rather than guessed, with a note that
production syncs from the Chamber's community calendar (thewindsorconnection.com) instead of
manual upkeep.

## Branding changes from the New Orleans Chef reference

| New Orleans Chef (reference) | Windsor Uncorked (this build) |
|---|---|
| Mardi Gras purple/green/gold palette | Merlot, sage, harvest gold, cream (wine-country palette) |
| "Krewe Chat" | "Crew Chat" / Group Planning |
| New Orleans cuisine & culture references | Sonoma County wine, cider, brewery & Russian River Valley references |
| French Quarter/city imagery | Windsor Town Green, SMART rail, vineyard rows |

Shared, brand-neutral platform terms (Crew Compatibility Scoring, Taste Profile Onboarding,
Guest Profile Memory, Silent Dietary Filtering, Scout AI) were kept as-is since they are
NthTrip's underlying product architecture shared across every brand and deployment, not New Orleans-specific branding.
