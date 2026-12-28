# Custom features on DSpace item page 

Optional additions to the item page, provided as patches for **DSpace 9.2**. Each feature has its own folder and can be installed on its own. They apply only to the traditional item page.

## Features

### Readers by country

A world map of the item's page views, with the same numbers in a table. Requires a GeoIP database (`usage-statistics.dbfile`).

![Readers by country](docs/images/readers-by-country.png)

**Folder:** [`readers-by-country-map`](readers-by-country-map) · **Patches:** backend, frontend

### Item page statistics

The item's total views and downloads, shown under the thumbnail.

![Item page statistics](docs/images/item-page-statistics.png)

**Folder:** [`item-page-statistics`](item-page-statistics) · **Patches:** backend, frontend

### Google Scholar

A button that searches Google Scholar for the item's title and first author.

![Google Scholar](docs/images/google-scholar.png)

**Folder:** [`google-scholar`](google-scholar) · **Patches:** frontend

### Share this item

Buttons to share the item's handle link (`https://hdl.handle.net/...`) on X, LinkedIn, Facebook or by email, or to copy it.

![Share this item](docs/images/share-this-item.png)

**Folder:** [`share-this-item`](share-this-item) · **Patches:** frontend

## Installation

Replace `<feature>` with the feature's folder name. Add `--check` to `git apply` to test a patch without changing anything.

**1. Backend**, only if the feature has a backend patch:

```bash
cd /path/to/DSpace
git apply /path/to/item-page-features/<feature>/dspace-9.2-<feature>.patch
mvn clean package
cd dspace/target/dspace-installer && ant update
```

Then restart Tomcat.

**2. Frontend:**

```bash
cd /path/to/dspace-angular
git apply /path/to/item-page-features/<feature>/dspace-angular-9.2-<feature>.patch
npm install
npm run build:prod
```

Then restart the UI.

**Notes**

- The patches change the default `dspace` theme. For another theme, copy the changes from `src/themes/dspace` and update the theme name in `untyped-item.component.ts`.
- If `usage-statistics.authorization.admin.usage` is `true`, only administrators see the statistics and the map.

### Installing several features

The frontend patches change the same item page files. Commit after each patch, and apply the next one with `git apply --3way`. Resolve the conflicts in `untyped-item.component.html` and `untyped-item.component.ts` by keeping the additions from both sides, with a single "Full item page" button and no duplicate lines.

### Removing a feature

Run `git apply -R` with the same patch, or `git revert` its commit if you installed several. Then rebuild and restart.
