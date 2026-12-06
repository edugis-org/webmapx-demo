---
config: config/docs/tools/isochrone.json
tagline: Shows where you can get within a chosen time or distance.
status: stable
audience: [interactive, embedder, developer]
source:
  - src/components/webmapx-isochrone-tool.ts
tests:
  - tests/tool-registration.test.ts
related: [routing, buffer, geoprocessing]
---

## what

An isochrone is the area you can reach from a point within a given time. Pick a
place, choose ten minutes on foot, and the result is the shape you can get to.

It is more realistic than a simple buffer. A 500 m circle around a station
assumes you can walk through buildings, across motorways, and over rivers. An
isochrone follows the network, so it grows along roads and stops at barriers.

Ranges can be by **time** or by **distance**, and several can be drawn at once
as nested bands. The default is four: 5, 10, 15, and 20 minutes, or 1, 2, 5,
and 10 km. They are shaded from the inside out, which reads as a catchment
rather than as a single edge.

Two services answer it, and which modes you get depends on which:

- **Valhalla**: the default. Free, no key. Car, truck, motorcycle, bicycle,
  pedestrian, and bus. It draws at most four bands per request.
- **OpenRouteService**: the alternative, offered only when the map has a key
  for it. Car, truck, bicycle, foot, and wheelchair.

The wheelchair profile, which only OpenRouteService has, is a different question
rather than a slower walk: it accounts for kerbs, steps, and surfaces, and its
shape can differ dramatically from the walking one on the same street.

## use

1. Open the tool and click a center point on the map.
2. Choose a mode, a range type, and the ranges you want.
3. Press **Calculate isochrone**. No route service is called until then. The button is
   off until there is a center, and while a request is running.
4. The bands are drawn, each in its own color from the inside out. **Clear**
   removes them. **Add as map layer** keeps them as a layer to analyze or export.

Each calculation replaces the last. Previous bands are removed before the new
request starts.

## embed

Add `isochrone` to a toolbar. It works straight away with **Valhalla**, which
needs no key. Valhalla is a free community server, and it can be slow or
unreachable.

To offer **OpenRouteService** as well, put its key in the map's API key setting
or as a `{key-openrouteservice}` placeholder in the config, resolved from the
`apikeys.json` beside the config. The service then appears in the **Service**
list. Every visitor shares that one key and its daily quota, which a class
working at the same time can use up. That is why Valhalla is the default.

## extend

Bands are colored by rank, smallest innermost, so minutes and kilometres read
the same way. Persisting adds them as an ordinary GeoJSON layer for later use in
Analysis.

OpenRouteService is called at `api.heigit.org/openrouteservice`. HeiGIT moved
the API there from `api.openrouteservice.org`, which no longer answers. Existing
keys work unchanged.

Travel modes are not a shared vocabulary: OpenRouteService says `driving-car`
where Valhalla says `auto`. Resolve the selected mode against the active
service before sending the request.
