# Journey

A mobile-first walking and running tracker. Everyday distance advances a virtual
journey between real cities and builds a passport of collectible stamps.

The retention bet is the growing journey: the next city gives today's activity a
nearby destination, while collected places and the activity calendar make return
visits feel cumulative. The concept can be evaluated through repeat visits after
the first arrival and sustained walking days; the demo does not collect analytics.

## Run locally

Use Node 22.21.1 or newer (`.nvmrc` pins the tested version), then:

```bash
npm install && npm run dev
```

Open [localhost:3000](http://localhost:3000). No account, API key, or setup service is required.

## Try the daily moment

- The page opens with no city selected, activity history, collected stamps, or saved cities. Typing a city searches automatically; selecting it saves that city for reuse during the current session. Refresh clears saved choices. Choose a city or use browser location to start its automatic itinerary at zero.
- The first tap on the sync icon beside Health Connect populates months of past activity and stamps, then imports enough new activity to unlock that route’s first destination. Older distance does not advance the chosen route. Repeating sync does not add more distance. “Demo” identifies the source.
- Edit today's total or choose a past calendar day and tap the readout’s edit icon. Corrections update history, lifetime distance, and current-journey progress; switch between meters/kilometers and miles.
- Choose a starting city or use browser location. Previously earned stamps and activity remain; each different starting city begins a new journey at zero.
- Drag or pinch the map to discover eligible cities and extend the connected itinerary ahead. Tap any planned stop for kilometers remaining; local views show frameless city illustrations over warm fading halos, with a larger next stop and gold capital halos. Crowded icons and country views use compact dots; zoom in for more illustrations. A dark teal map sets off the bright landmarks and mint route. Discovery preserves existing legs and distance already walked. Use the country/route controls to reframe. Choose Brasília or Goiânia to try Brazil.
- Collected map cities have orange checks, including when their illustrations collapse to dots.
- Grand discoveries awards special state/district and country badges against the full municipality registries. Origins count; old journey stamps remain valid. Hawaii is not yet supported, so US country completion stays locked.
- National and state capitals have brighter gold milestone stamps; nearby ordinary cities retain standard stamps. The itinerary visits the nearest eligible city within the current state first, then crosses to another state once its available city catalog is exhausted. It does not return to departed states.
- The passport country dropdown grows from cities you select, with one option per country. Demo backfill alone does not add unselected countries. The current country follows your starting city. Passport browsing does not change the map or active journey.
- Explore the populated monthly calendar and scroll down the vertical yearly grid. History initially selects yesterday. Activity history stays shared across countries.

## How it works

`app/page.tsx` holds one in-memory journey reducer. `lib/data.ts` loads the sample
account and offline city catalog. Pure functions calculate effective daily distance,
route progress, history colors, and the passport; components render those results.
Changes flow through the reducer, so the map, calendar, and rewards share the same
activity records. There is no backend or separate history store.

City lookup uses Photon with a four-second timeout and a local fallback. Brazilian results also match a bundled IBGE municipality name/state list, excluding Brasília’s administrative regions even when the provider labels them as cities. Fonte: [IBGE municipality API](https://servicodados.ibge.gov.br/api/v1/localidades/municipios?orderBy=nome), retrieved November 23, 2026. US results match a bundled [Census municipal registry](https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.html), including municipal towns and excluding unincorporated census-designated communities. Both eligibility checks work offline. City-layer municipality/boundary records pass these checks too; the saved catalog includes a São Paulo cluster for offline search. Lookup results are bounded and separate from the map tile labels. Endpoint lookahead tries surrounding areas when nearest results repeat known stops; “Find more cities” retries an exhausted lookup. Archived collected cities can connect a new itinerary without awarding duplicate stamps. Location
chooses the origin; it does not measure walks. City-to-city distances are straight-line
virtual segments on a geographic map, not walking directions. Leaflet supplies map interaction; OpenStreetMap street tiles need no key. Local US/Brazil outlines and route markers remain available if tiles fail. Browser geolocation needs
permission and a secure context (localhost works).

The demo uses a fixed November 22, 2026 sample day, with August–November activity from a completed Brazil journey, three days on a past Washington route, and a route-specific on-demand health reading. Lifetime distance and both history views use those same records. Refreshing resets local state. Native health access,
persistence, authentication, and payments are outside the current implementation.

Use `npm run format` to format source code with Prettier (80-character preferred
line width), `npm run format:check` to check formatting, and `npm run lint:fix`
to apply available ESLint fixes. Data snapshots, artwork, and documentation are
excluded from automatic formatting.

Run `npm test`, `npm run lint`, and `npm run build` for verification. The complete
requirements, decisions, implementation notes, and validation are in [the feature
plan](docs/plan.md). Original SVG artwork and design studies are documented in the
[asset handoff](design/journey/game/README.md). Development assistance used Codex and
project-local skills; [skill provenance and licenses](docs/skills.md) are retained.

<details>
<summary>Original challenge brief</summary>

# Design Engineer take-home

Thanks for making it this far. This is the part we care about most, and it's small
on purpose. Everything you need is right here in this repo, and your work stays
yours.

## What to build

The main daily moment of an app that helps someone stick with one daily goal. That's
the screen where they do the thing each day, mark it done, and get a little sense of
progress that makes them want to come back tomorrow. Just that one screen. You don't
need to build the rest of the app.

You pick the goal: learning a language, saving money, winding down for sleep, a small
creative habit, whatever you like. We want to see what you choose and why.

Build it in `app/page.tsx`. Design for a phone first, since that's how we'll look at
it. Making it responsive for desktop too is up to you.

## The thing I really want you to get

This kind of app only makes money as a subscription, and we don't make a cent until
someone sticks around for about three billing cycles (five is where it really pays
off). People don't stay because we nag them. They stay because they got hooked on one
thing early, something they'd miss if it disappeared.

So pick the one thing you think people would get hooked on, and build the daily moment
around it. Tell me where you're placing that bet.

## A few rules

- Start from this scaffold, don't rebuild it from scratch. We use the same starting
  point for everyone, and we'll build on your version together later, so keep it
  runnable.
- Data's up to you. There's a sample file at `data/sample.json` to use and reshape, or
  if it fits your idea, pull from a free external API (word of the day, quotes, FX rates,
  whatever). Showing some REST chops is a plus. Two rules either way: don't stand up your
  own backend, database, or auth, and keep it running for us out of the box, so nothing
  that needs an API key or a signup we'd have to create, and have it fall back gracefully
  if the API is slow or down. Interactions like checking a thing off or a streak ticking
  up can just live in local state.
- Plan for about 5 hours. Please don't go way over. If you've got bigger ideas, jot
  them down instead of building them.

Skip whatever doesn't matter here: no sign-in, no real payments (just show where a paid
feature would go), no empty states or edge cases. A small, clean, working thing beats a
big fragile one every time.

## Running it

```bash
npm install && npm run dev
```

It opens at http://localhost:3000 and reloads as you edit. Use Node 22.21.1 or
newer; `.nvmrc` pins the tested version.

## Sending it back

Work in your own copy (clone it, or hit "Use this template"). Please don't push to this
repo or open a PR against it.

When you're done, email me at jamieson@chooseyourhorizon.com with either a zip of your
project (skip `node_modules`) or a link to your own repo. Make sure it still runs with
one command, since we'll build on it together in a short live session. Deploying it
somewhere like Vercel is optional, a nice bonus but we don't score it.

Send a quick note on your thinking too: what you looked at for inspiration, what you
chose and why, the one thing you're betting people get hooked on, and what you'd measure
or test to know it's working. A short write-up or a Loom under 5 minutes is perfect. And
tell me what tools you used, including AI. We use it, and using it well is a plus.

## How we'll look at it

Mostly the design: is it clear, nice to use on a phone, and does it actually make you
want to come back? We also care that it's built with some consistency instead of random
one-off styles, that your product bet makes sense, and that we can run it and follow
your thinking.

If anything's unclear, just email me before you start. Honestly, a good question counts
in your favor.

Have fun with it, and be creative. I'm excited to see what you come up with. And don't
skip the write-up, that's how I get a feel for the way you think.

Jamieson

</details>

Map sources and the Leaflet license are documented in the [asset handoff](design/journey/game/README.md#country-expansion).
