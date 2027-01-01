# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project does not use version numbers; entries are grouped by date.

## [Unreleased]

### Added

- **Altmetric Badge** (`altmetric-badge/`): frontend patch that shows an
  Altmetric badge on the item page for each DOI in `dc.identifier.doi`,
  hidden when Altmetric has no mentions. Includes an
  `item.altmetric.enabled` setting to turn the feature off.

## 2026-12-28

### Added

- **Readers by Country** (`readers-by-country-map/`): backend and frontend
  patches showing an interactive world map and table of item page views by
  country, based on DSpace usage statistics and GeoIP data.
- **Item Page Statistics** (`item-page-statistics/`): backend and frontend
  patches showing total item page views and downloads underneath the item
  thumbnail.
- **Google Scholar Integration** (`google-scholar/`): frontend patch adding
  a Google Scholar search button using the item's title and first author.
- **Share This Item** (`share-this-item/`): frontend patch adding sharing
  options for X, LinkedIn, Facebook, and email, plus copying the item's
  persistent Handle URL to the clipboard.
