# Google Scholar

Adds a button beside "Full item page" that searches Google Scholar for the item, in a new tab.

## How it works

`GoogleScholarLinkComponent` builds an ordinary search link from the item's metadata. It makes no request to Google itself.

```
https://scholar.google.com/scholar?q="<title>" author:"<surname>"
```

- **Title:** `dc.title`, searched as an exact phrase. Double quotes and trailing punctuation are removed, and titles are cut at 200 characters.
- **Author:** the surname from the first `dc.contributor.author`, or `dc.creator` if there is none. Names not written as "Surname, Given" are left out, because a wrong author would hide the right result.

The button is hidden when the item has no title or is not discoverable.

## Source files

Paths starting with `…/` are inside `src/themes/dspace/app/item-page/simple/item-types/untyped-item/`.

| File | Change | Purpose |
|---|---|---|
| `…/google-scholar/google-scholar-link.component.ts` | New | The button and the search link |
| `…/google-scholar/google-scholar-link.component.spec.ts` | New | Unit tests |
| `…/untyped-item.component.html` | New | Copy of the default item page template, plus the button |
| `…/untyped-item.component.ts` | New | `dspace` theme version of the item page component |
| `src/themes/dspace/eager-theme.module.ts` | Changed | Registers that component, so Angular uses it |
| `src/assets/i18n/en.json5` | Changed | English labels |

## Configuration

None. Installing the patch turns the feature on.

## Installation

The patch is made against the original dspace-angular 9.2 source. Add `--check` to `git apply` to test it without changing anything. No backend change is needed.

```bash
cd /path/to/dspace-angular
git apply /path/to/google-scholar/dspace-angular-9.2-google-scholar.patch
npm install
npm run build:prod
```

Then restart the UI.

If another item page feature is already installed, commit it first and use `git apply --3way`. Resolve the conflicts in `untyped-item.component.html` and `untyped-item.component.ts` by keeping the additions from both sides.

## Making changes

- **Search terms:** `buildGoogleScholarUrl()` in the component.
- **Title length:** `MAX_TITLE_LENGTH` in the component.
- **When the button appears:** the `@if (object.isDiscoverable)` around `<ds-google-scholar-link>` in `untyped-item.component.html`.

## Tests

```bash
npx ng test --watch=false --configuration test --browsers=ChromeHeadless --include='**/google-scholar/*.spec.ts'
```
