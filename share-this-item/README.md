# Share this item

Adds buttons to the item page for sharing the item on X, LinkedIn, Facebook or by email, or copying its link.

## How it works

`ItemSocialShareComponent` builds ordinary share links. It loads no scripts from the social networks.

**The shared link** is always the item's handle, as `https://hdl.handle.net/<prefix>/<suffix>`:

1. Handles are read from `dc.identifier.uri`. Repository addresses such as `https://<your-site>/handle/<prefix>/<suffix>` are converted to the same form.
2. If there are several, the item's own handle is preferred. It is also used when the metadata has none.
3. DOIs are never used.

**The buttons**

- X, LinkedIn, Facebook and Email are always shown.
- "Share" opens the system share menu, and appears only in browsers that support it.
- "Copy link" confirms with "Copied" for two seconds, and announces it to screen readers.

"Share" and "Copy link" rely on browser features that work only over HTTPS or on `localhost`.

The section is hidden when the item has no handle or is not discoverable.

## Source files

Paths starting with `…/` are inside `src/themes/dspace/app/item-page/simple/item-types/untyped-item/`.

| File | Change | Purpose |
|---|---|---|
| `…/social-share/item-social-share.component.ts` | New | The buttons and the shared link |
| `…/social-share/item-social-share.component.spec.ts` | New | Unit tests |
| `…/untyped-item.component.html` | New | Copy of the default item page template, plus the share section |
| `…/untyped-item.component.ts` | New | `dspace` theme version of the item page component |
| `src/themes/dspace/eager-theme.module.ts` | Changed | Registers that component, so Angular uses it |
| `src/assets/i18n/en.json5` | Changed | English labels |

## Configuration

None. Installing the patch turns the feature on. Your handles must be registered, so that they open from `hdl.handle.net`.

## Installation

The patch is made against the original dspace-angular 9.2 source. Add `--check` to `git apply` to test it without changing anything. No backend change is needed.

```bash
cd /path/to/dspace-angular
git apply /path/to/share-this-item/dspace-angular-9.2-share-this-item.patch
npm install
npm run build:prod
```

Then restart the UI.

If another item page feature is already installed, commit it first and use `git apply --3way`. Resolve the conflicts in `untyped-item.component.html` and `untyped-item.component.ts` by keeping the additions from both sides.

## Making changes

- **Add, remove or reorder networks:** edit `SHARE_PLATFORMS` in the component. A new one also needs an `item.share.<key>` label in `en.json5`.
- **Change the shared link:** `getShareUrl()` and `toHandleUrl()` in the component, for example to use your own handle server.
- **When the section appears:** the `@if (object.isDiscoverable)` around `<ds-item-social-share>` in `untyped-item.component.html`.

## Tests

```bash
npx ng test --watch=false --configuration test --browsers=ChromeHeadless --include='**/social-share/*.spec.ts'
```
