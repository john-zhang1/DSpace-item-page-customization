# Altmetric badge

Shows an [Altmetric](https://www.altmetric.com/) badge on the item page, with the online attention the item has received.

## How it works

1. `AltmetricBadgeComponent` reads the DOI from `dc.identifier.doi` and adds a placeholder for the badge. An item with several DOIs gets one badge for each.
2. In the browser, it loads Altmetric's script, which looks up the DOI and draws the badge: a donut with the score, and the sources beside it.

**The DOI** can be stored on its own or with something in front of it, such as `https://doi.org/10.1000/a` or `doi:10.1000/a`. Values that are not DOIs are ignored.

The badge is hidden when Altmetric has no mentions of the DOI. When the item has no DOI, Altmetric's script is not loaded.

The script comes from Altmetric's servers (`d1bxh8uas1mnw7.cloudfront.net` and `*.altmetric.com`), so Altmetric receives the DOI and the reader's IP address. If your site sends a Content Security Policy, allow these hosts.

## Source files

Paths starting with `…/` are inside `src/themes/dspace/app/item-page/simple/item-types/untyped-item/`.

| File | Change | Purpose |
|---|---|---|
| `…/altmetric-badge/altmetric-badge.component.ts` | New | Finds the DOIs and loads Altmetric's script |
| `…/altmetric-badge/altmetric-badge.component.html`, `.scss` | New | The badge placeholder and its spacing |
| `…/altmetric-badge/altmetric-badge.component.spec.ts` | New | Unit tests |
| `…/untyped-item.component.html` | New | Copy of the default item page template, plus the badge |
| `…/untyped-item.component.ts` | New | `dspace` theme version of the item page component |
| `src/themes/dspace/eager-theme.module.ts` | Changed | Registers that component, so Angular uses it |
| `src/config/item-config.interface.ts` | Changed | Adds the `item.altmetric.enabled` setting |
| `src/config/default-app-config.ts` | Changed | Default value of the setting |
| `src/environments/environment.test.ts` | Changed | Value of the setting in unit tests |
| `config/config.example.yml` | Changed | Documents the setting |

## Configuration

Installing the patch turns the feature on. To turn it off, set this in `config/config.prod.yml` and restart the UI:

```yaml
item:
  altmetric:
    enabled: false
```

Altmetric's script is then not loaded at all. The `altmetrics.cfg` file in the DSpace backend has no effect on this badge.

## Installation

The patch is made against the original dspace-angular 9.2 source. Add `--check` to `git apply` to test it without changing anything. No backend change is needed.

```bash
cd /path/to/dspace-angular
git apply /path/to/altmetric-badge/dspace-angular-9.2-altmetric-badge.patch
npm install
npm run build:prod
```

Then restart the UI.

If another item page feature is already installed, commit it first and use `git apply --3way`. Resolve the conflicts in `untyped-item.component.html` and `untyped-item.component.ts` by keeping the additions from both sides.

## Making changes

- **Badge style:** the `data-*` attributes in `altmetric-badge.component.html`. Altmetric's [badge documentation](https://docs.altmetric.com/badges/) lists the options.
- **Show the badge without mentions:** remove `data-hide-no-mentions` from the same file.
- **Read the DOI from another field:** the `[fields]` list on `<ds-altmetric-badge-field>` in `untyped-item.component.html`.
- **Move the badge:** move the `<ds-altmetric-badge-field>` tag in the same file.

## Tests

```bash
npx ng test --source-map=true --watch=false --configuration test --browsers=ChromeHeadless --include='**/altmetric-badge/*.spec.ts'
```
