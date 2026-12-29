# Readers by country

Shows a world map on the item page, with each country shaded by the number of page views the item received from it.

## How it works

1. `ItemCountryMapComponent` sits in an `@defer (on viewport)` block at the bottom of the item page. Nothing is requested until the reader scrolls to it, and it renders only in the browser.
2. It requests two usage reports that DSpace already provides, so there is no new endpoint:
   - `/api/statistics/usagereports/{uuid}_TopCountries`: views per country
   - `/api/statistics/usagereports/{uuid}_TotalVisits`: all views
3. Views in the total that have no country are listed as "Unknown location".
4. `buildView()` combines the reports with the country outlines in `country-map.json` and draws them as SVG. No map library or tile server is involved.
5. Countries are shaded in steps: 1, 2–9, 10–99, 100–999 and 1,000+ views.

A table replaces the map when the item has fewer than 10 views or the outlines cannot be loaded. Nothing is shown when the item has no views or the reader may not see the statistics.

## Source files

**Backend**

| File | Change | Purpose |
|---|---|---|
| `dspace/config/modules/usage-statistics.cfg` | Changed | Raises `usage-statistics.topCountriesLimit` from 100 to 300 |

**Frontend**

Paths starting with `…/` are inside `src/themes/dspace/app/item-page/simple/item-types/untyped-item/`.

| File | Change | Purpose |
|---|---|---|
| `…/country-map/item-country-map.component.ts` | New | Loads the reports and prepares the map and table |
| `…/country-map/item-country-map.component.html` | New | Map, tooltip, legend and table |
| `…/country-map/item-country-map.component.scss` | New | Layout and colors, for light and dark mode |
| `…/country-map/item-country-map.component.spec.ts` | New | Unit tests |
| `src/themes/dspace/assets/geo/country-map.json` | New | Country outlines and tooltip positions |
| `…/untyped-item.component.html` | New | Copy of the default item page template, plus the map |
| `…/untyped-item.component.ts` | New | `dspace` theme version of the item page component |
| `src/themes/dspace/eager-theme.module.ts` | Changed | Registers that component, so Angular uses it |
| `src/assets/i18n/en.json5` | Changed | English labels |

## Configuration

The feature has no on/off switch. These DSpace settings affect it:

| Setting | Effect |
|---|---|
| `usage-statistics.dbfile` | Path to the GeoIP database. **Required**: without it, views have no country |
| `usage-statistics.topCountriesLimit` | Views from countries beyond this limit count as "Unknown location" |
| `usage-statistics.authorization.admin.usage` | If `true`, only administrators see the map |
| `solr-statistics.query.filter.isBot` | If `true` (default), views marked as robots are left out |

## Installation

The patches are made against the original DSpace 9.2 source. Add `--check` to `git apply` to test a patch without changing anything.

**1. Backend**

```bash
cd /path/to/DSpace
git apply /path/to/readers-by-country-map/dspace-9.2-readers-by-country-map.patch
mvn clean package
cd dspace/target/dspace-installer && ant update
```

Then restart Tomcat.

**2. Frontend**

```bash
cd /path/to/dspace-angular
git apply /path/to/readers-by-country-map/dspace-angular-9.2-readers-by-country-map.patch
npm install
npm run build:prod
```

Then restart the UI.

If another item page feature is already installed, commit it first and use `git apply --3way`. Resolve the conflicts in `untyped-item.component.html` and `untyped-item.component.ts` by keeping the additions from both sides.

## Making changes

- **Minimum views for the map:** `COUNTRY_MAP_MIN_VIEWS` in the component.
- **Shading steps:** `viewBin()` in the component, and the matching legend in the template.
- **Colors:** the `--cm-bin-*` variables in the `.scss` file. Dark mode has its own set.
- **Outlines:** `country-map.json` holds SVG paths by ISO two-letter country code, from [Natural Earth](https://www.naturalearthdata.com/) 1:110m data in the Equal Earth projection. To use another projection, regenerate the file.
- **Other themes:** the outlines are loaded from `assets/dspace/geo/`. Update `COUNTRY_MAP_DATA_URL` if you move them.

## Tests

```bash
npx ng test --watch=false --configuration test --browsers=ChromeHeadless --include='**/country-map/*.spec.ts'
```
