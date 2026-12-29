# Item page statistics

Shows the item's total views and total downloads under the thumbnail on the item page.

## How it works

1. The backend adds a `statistics` link to every item, served at `/api/core/items/{uuid}/statistics`:

   ```json
   {
     "id": "<item uuid>",
     "totalViews": 2917,
     "totalDownloads": 216,
     "lastMonthViews": 35,
     "type": "itemstatistics"
   }
   ```

2. `ItemStatisticsLinkRepository` counts matching records in the Solr statistics core. Views are the item's own records; downloads are the records of its files.
3. In the UI, `StatisticsFieldComponent` follows the link through `ItemStatisticsDataService` and shows the two totals. `lastMonthViews` is available but not displayed.

The endpoint requires READ permission on the item. If the request fails, or the backend patch is not installed, the counts are not shown.

## Source files

**Backend**, in `dspace-server-webapp/src/main/java/org/dspace/app/rest/`

| File | Change | Purpose |
|---|---|---|
| `repository/ItemStatisticsLinkRepository.java` | New | Checks access and counts views and downloads |
| `model/ItemStatisticsRest.java` | New | The response |
| `model/hateoas/ItemStatisticsResource.java` | New | HAL wrapper for the response |
| `model/ItemRest.java` | Changed | Adds the `statistics` link to items |

The integration tests are in `dspace-server-webapp/src/test/java/org/dspace/app/rest/ItemStatisticsLinkRepositoryIT.java` (new).

**Frontend**

Paths starting with `…/` are inside `src/themes/dspace/app/item-page/simple/item-types/untyped-item/`.

| File | Change | Purpose |
|---|---|---|
| `…/statistics-field/statistics-field.component.ts`, `.html` | New | Shows the counts |
| `…/statistics-field/statistics-field.component.spec.ts` | New | Unit tests |
| `src/app/core/data/item-statistics-data.service.ts` | New | Requests the statistics |
| `src/app/core/data/item-statistics-data.service.spec.ts` | New | Unit tests |
| `src/app/core/shared/item-statistics.model.ts` | New | Model for the response |
| `src/app/core/shared/item-statistics.resource-type.ts` | New | Resource type for the model |
| `src/app/core/shared/item.model.ts` | Changed | Adds the `statistics` link to `Item` |
| `src/app/core/data-services-map.ts` | Changed | Registers the data service |
| `src/app/core/provide-core.ts` | Changed | Registers the model |
| `…/untyped-item.component.html` | New | Copy of the default item page template, plus the counts |
| `…/untyped-item.component.ts` | New | `dspace` theme version of the item page component |
| `src/themes/dspace/eager-theme.module.ts` | Changed | Registers that component, so Angular uses it |
| `src/assets/i18n/en.json5` | Changed | English labels |

## Configuration

The feature has no on/off switch and adds no settings. These DSpace settings affect it:

| Setting | Effect |
|---|---|
| `usage-statistics.authorization.admin.usage` | If `true`, only administrators see the counts |
| `solr-statistics.query.filter.isBot` | If `true` (default), records marked as robots are left out |
| `solr-statistics.query.filter.bundles` | Which bundles count as downloads (default `ORIGINAL`) |

## Installation

The patches are made against the original DSpace 9.2 source. Add `--check` to `git apply` to test a patch without changing anything.

**1. Backend**

```bash
cd /path/to/DSpace
git apply /path/to/item-page-statistics/dspace-9.2-item-page-statistics.patch
mvn clean package
cd dspace/target/dspace-installer && ant update
```

Then restart Tomcat. Install the backend first, because the UI needs its endpoint.

**2. Frontend**

```bash
cd /path/to/dspace-angular
git apply /path/to/item-page-statistics/dspace-angular-9.2-item-page-statistics.patch
npm install
npm run build:prod
```

Then restart the UI.

If another item page feature is already installed, commit it first and use `git apply --3way`. Resolve the conflicts in `untyped-item.component.html` and `untyped-item.component.ts` by keeping the additions from both sides.

## Making changes

- **Show last month's views:** add `statsRD.payload.lastMonthViews` to `statistics-field.component.html`, with a label in `en.json5`.
- **Add another count:** add a query in `ItemStatisticsLinkRepository`, then the field in both `ItemStatisticsRest` and `item-statistics.model.ts`.
- **Move the counts:** move the `<ds-statistics-field>` tag in `untyped-item.component.html`.

## Tests

Frontend:

```bash
npx ng test --watch=false --configuration test --browsers=ChromeHeadless --include='**/statistics-field/*.spec.ts' --include='**/item-statistics-data.service.spec.ts'
```

Backend:

```bash
mvn install -DskipIntegrationTests=false -Dit.test=org.dspace.app.rest.ItemStatisticsLinkRepositoryIT -DfailIfNoTests=false
```
