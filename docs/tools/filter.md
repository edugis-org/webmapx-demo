---
config: config/docs/tools/filter.json
tagline: Shows only the features of a layer that meet your conditions.
status: stable
audience: [interactive, embedder, developer]
source:
  - src/components/webmapx-filter-tool.ts
  - src/utils/layer-filter.ts
tests:
  - tests/layer-filter.test.ts
related: [layerOverview, geoprocessing, buffer, info]
---

## what

Filter keeps only the features you ask for. Which countries have more than 50
million inhabitants? Which towns have a name that starts with *Bad*? Choose a
layer, write one or more conditions on its attributes, and only the features
that meet them stay on the map.

A condition is an attribute, a test, and a value. The tests depend on what the
attribute holds:

- **Text**: is, is not, contains, does not contain, starts with, ends with.
  Capitals make no difference.
- **Numbers**: is, is not, is less than, is at most, is more than, is at least.
- **Every attribute**: has no value, has a value. A feature without a value
  never passes a number test.

With more than one condition, choose whether a feature must meet **all
conditions** or **any condition**.

A filter is a filter: a feature that does not pass is not there, for every
tool. Editing, buffer, analysis, and the info tool see only what passes, for as
long as the filter is on.

There are two ways to filter:

- **A new layer**, the default. Its name joins the original's and the filter,
  for example *World countries: NAME is Egypt*. It holds only the features that
  pass and looks like the original, which the tool hides. Show the original
  again in the legend, and remove the new layer there when you no longer need
  it.
- **Filter this layer itself** filters the layer you chose. The features that
  do not pass are gone from it until you press **Clear**. Another layer that
  draws the same data is not affected.

## use

1. Open Filter and choose a layer.
2. Choose an attribute, a test, and a value. The value field suggests values
   found in the layer, and you can type any other.
3. Use **Add condition** for more conditions, and choose **All conditions** or
   **Any condition**.
4. Tick **Filter this layer itself** if you want the layer filtered rather than
   a new layer.
5. Press **Filter**, or press **Enter** in a value field. The panel says how
   many features match.

**Clear** removes a filter you put on the layer itself. In the panel's layer
list, a layer filtered that way shows "(filtered)" after its name.

Closing the panel leaves the filter on. A permalink keeps it, and so does
switching to another map engine.

## embed

Add `filter` to a toolbar. There are no options: the tool works on whatever
layers the map shows.

A filter the layer already has keeps working. The one you add comes on top, so
a feature must pass both.

Not every layer works the same way:

- A **GeoJSON** layer is filtered as a whole, and the panel reports how many of
  its features match.
- A **tiled** vector layer only offers the attributes and values found in the
  current view, and the panel says so. It is filtered as it is drawn. Tools read
  a tiled layer from what is drawn, so they also see only what passes.
- A layer drawn from a **remote style document**, which most vector basemaps
  are, is not offered: its sub-layers are not in the map's configuration.

## extend

`utils/layer-filter.ts` turns the conditions into a MapLibre filter expression
and puts it on top of each sub-layer's own filter as `["all", <own>, <viewer's>]`.
Removing it again finds that shape and leaves the sub-layer's own filter behind,
so nothing has to be stored beside the layer.

Filtering a GeoJSON layer in place cuts its source data down with
`setSourceData` and keeps the full data for **Clear**. A source that another
layer draws from too is split off first, so the filter holds for this layer
only. Drawing through the filter alone was not enough: edit, buffer, and
analysis read the whole GeoJSON source, so filtering countries to Egypt and
then editing brought every country back.

The permalink records the filter and its mode in the tool's state, and an
engine switch replays it. The compare tool replays filters onto its frozen map.
