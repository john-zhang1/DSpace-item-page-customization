# DSpace Item Page Customizations

A collection of optional enhancements for the **DSpace 9.2 traditional item page**.

This repository provides ready-to-apply patches for extending the standard DSpace item page with additional functionality, including usage statistics, geographic readership visualization, Google Scholar integration, social sharing, and Altmetric attention badges.

Each customization is maintained independently and can be installed individually or combined with other customizations.

## Features

### 1. Readers by Country

Displays the geographic distribution of an item's readership.

![Readers by country](docs/images/readers-by-country.png)

Features:
- Interactive world map showing item page views by country.
- Tabular presentation of page-view statistics by country.
- Geographic visualization based on DSpace usage statistics and GeoIP data.

**Requirements:** A configured GeoIP database (`usage-statistics.dbfile`).

**Implementation:** Backend and frontend patches.

Directory: [`readers-by-country-map/`](readers-by-country-map/)

### 2. Item Page Statistics

Displays the item's usage statistics directly on its item page, underneath the item thumbnail.

![Item page statistics](docs/images/item-page-statistics.png)

Features:
- Total item page views.
- Total item downloads.

**Implementation:** Backend and frontend patches.

Directory: [`item-page-statistics/`](item-page-statistics/)

### 3. Google Scholar Integration

Adds a Google Scholar search button to the item page.

![Google Scholar](docs/images/google-scholar.png)

Features:
- Searches Google Scholar using the item's title and first author.
- Provides convenient access to related scholarly publications and citation information.

**Implementation:** Frontend patch.

Directory: [`google-scholar/`](google-scholar/)

### 4. Share This Item

Adds social sharing options to the item page.

![Share this item](docs/images/share-this-item.png)

Features:
- Share item links on X, LinkedIn, and Facebook.
- Share item links through email.
- Copy the item's persistent Handle URL to the clipboard.

**Implementation:** Frontend patch.

Directory: [`share-this-item/`](share-this-item/)

### 5. Altmetric Badge

Displays an Altmetric badge showing the online attention an item has received.

![Altmetric badge](docs/images/altmetric-badge.png)

Features:
- Reads the DOI from `dc.identifier.doi`; an item with several DOIs gets one badge for each.
- Shows the Altmetric donut with its score and the sources of attention beside it.
- Hidden when Altmetric has no mentions of the DOI; items without a DOI load nothing.
- Can be turned off with the `item.altmetric.enabled` setting.

**Requirements:** A DOI in `dc.identifier.doi`. The badge script is loaded from Altmetric's servers, so a Content Security Policy must allow those hosts.

**Implementation:** Frontend patch.

Directory: [`altmetric-badge/`](altmetric-badge/)

---

## Compatibility

| Component | Supported version |
|---|---|
| DSpace Backend | 9.2 |
| DSpace Angular | 9.2 |
| Item page | Traditional item page |
| Theme | Default `dspace` theme (additional configuration required for custom themes) |

**Important:** These patches are developed for DSpace 9.2. They have not been established as compatible with other DSpace releases.

The customizations apply to the traditional item page, not necessarily to entity-specific pages or other customized item-page implementations.

## Prerequisites

Before applying the patches, ensure that you have:

- A working DSpace 9.2 backend installation.
- A working DSpace Angular 9.2 frontend installation.
- Git installed on both source code repositories.
- Maven and Ant configured for backend builds.
- Node.js and npm configured for frontend builds.
- Appropriate permissions to rebuild and deploy DSpace.

For the Readers by Country feature, a GeoIP database must also be configured.

## Installation

Each feature can be installed independently. Follow the instructions below for the corresponding backend and frontend patches.

### Step 1. Prepare your environment

Navigate to the DSpace backend source directory:

```bash
cd /path/to/DSpace
```

Navigate to the DSpace Angular source directory when applying frontend patches:

```bash
cd /path/to/dspace-angular
```

Before applying patches:

- Back up your source code and configuration.
- Commit or otherwise preserve your existing changes.
- Ensure that the working trees are clean.
- Verify that your source code corresponds to DSpace 9.2.

### Step 2. Apply the backend patch (if applicable)

For features that include a backend patch:

```bash
cd /path/to/DSpace

git apply --check \
  /path/to/DSpace-item-page-customization/<feature>/dspace-9.2-<feature>.patch
```

If the check succeeds, apply the patch:

```bash
git apply \
  /path/to/DSpace-item-page-customization/<feature>/dspace-9.2-<feature>.patch
```

Build and deploy the backend:

```bash
mvn clean package

cd dspace/target/dspace-installer

ant update
```

Restart the DSpace backend application (Tomcat).

### Step 3. Apply the frontend patch (if applicable)

For features that include a frontend patch:

```bash
cd /path/to/dspace-angular

git apply --check \
  /path/to/DSpace-item-page-customization/<feature>/dspace-angular-9.2-<feature>.patch
```

If the check succeeds, apply the patch:

```bash
git apply \
  /path/to/DSpace-item-page-customization/<feature>/dspace-angular-9.2-<feature>.patch
```

Install dependencies and build the production frontend:

```bash
npm install

npm run build:prod
```

Deploy the updated frontend and restart the DSpace Angular application.

### Step 4. Verify the installation

After deploying the changes:

1. Open a DSpace item page.
2. Confirm that the selected customization appears as expected.
3. Verify that the displayed statistics and links work correctly.
4. Check browser and backend logs for errors.
5. Confirm that existing item-page functionality remains intact.

---

## Installing Multiple Features

Multiple customizations can be installed together.

However, because the frontend patches may modify the same Angular component files, applying them independently can result in patch conflicts.

Recommended procedure:

1. Apply the first feature's backend and frontend patches.
2. Verify the changes and commit the modifications.
3. Apply the next feature's frontend patch using three-way merging:

```bash
git apply --3way \
  /path/to/DSpace-item-page-customization/<feature>/dspace-angular-9.2-<feature>.patch
```

4. Resolve any conflicts.
5. Preserve the additions from both customizations.

In particular, review:

- `untyped-item.component.html`
- `untyped-item.component.ts`

Ensure that the customizations coexist correctly and that only one **Full item page** button is present.

Repeat the process for additional features.

Apply the backend patches in the same manner when multiple backend customizations are required.

After all patches have been applied, rebuild and redeploy the affected applications.

## Configuration Notes

### Custom Themes

The frontend patches modify the default `dspace` theme.

If your installation uses a custom theme:

1. Review the modifications under `src/themes/dspace`.
2. Copy the relevant changes into your custom theme.
3. Update the theme name referenced in `untyped-item.component.ts`.
4. Rebuild and deploy the frontend.

### Usage Statistics Authorization

DSpace usage statistics may be restricted by the following configuration:

```properties
usage-statistics.authorization.admin.usage = true
```

When this setting is enabled, only administrators can access the usage statistics and geographic readership map.

### GeoIP Configuration

The Readers by Country feature requires a GeoIP database.

Configure the database location through the DSpace property:

```properties
usage-statistics.dbfile
```

Ensure that the database is accessible to the DSpace backend application.

---

## Removing a Customization

To remove an individual customization, reverse the corresponding patch.

For example:

```bash
git apply -R \
  /path/to/DSpace-item-page-customization/<feature>/dspace-angular-9.2-<feature>.patch
```

For features with backend patches, reverse those patches as well.

Alternatively, if each customization was committed separately, use Git to revert the corresponding commit:

```bash
git revert <commit-hash>
```

Rebuild and redeploy the affected applications after removing the customization.

## Troubleshooting

**Patch application fails**

- Verify that the DSpace source code matches the expected 9.2 version.
- Check whether local modifications affect the files targeted by the patch.
- Use `git apply --check` before applying a patch.
- When combining features, use `git apply --3way` and resolve conflicts carefully.

**Statistics are not displayed**

- Verify that DSpace usage statistics are enabled and being collected.
- Check the usage statistics configuration.
- Verify the administrator authorization settings.
- Check backend logs for errors.

**Geographic map is not displayed**

- Verify that the GeoIP database is configured and accessible.
- Check the `usage-statistics.dbfile` setting.
- Verify that geographic information is available in the usage statistics.

**Frontend changes are not visible**

- Confirm that the frontend build completed successfully.
- Verify that the updated frontend was deployed.
- Clear browser caches and reload the item page.

## License

Please refer to the repository's license information for applicable usage and redistribution terms.