# Changelog

All notable changes to Ollama Models Explorer, newest first. The project has no version numbers, so changes are grouped by date.

## 2026-12-20

### Changed
- The saved list of models is refreshed automatically every week (updates on 2026-11-15, 11-22, 11-29, 12-06, 12-13 and 12-20).

## 2026-11-14

### Added
- Every model on ollama.com is listed, official and community (about 17,600), with Official / Community / All tabs, downloads and last-updated columns.
- "Search ollama.com live" for models newer than the saved list.
- "Will it run on my computer?": detects your graphics card or Apple chip and marks each model as can run, barely fits, too big to run, or cloud.
- Estimated tokens per second for each model on your computer; sort and filter by speed.
- A details panel for every model: will it run, how fast, the exact `ollama run` command to copy, versions, context size and downloads.
- Compare up to four models side by side.
- What's new and Trending lists, quick picks, and more filters (updated, size, context, publisher, hide near-duplicates).
- Multi-select "I want to" and "Capabilities" filters.
- Shareable links that keep your search, filters, comparison and open model.
- Tooltips that explain every badge, number, heading and button in plain words.
- Rows show the size range, download size and whether the model is dense or mixture-of-experts.
- Phone layout, light and dark mode.
- JSON API (`/api/v1/models`) and an RSS feed (`/feed.xml`).

### Changed
- New page design: filter sidebar, uniform rows, and no layout jumping; the search box stays in place on every tab.
- Loading shimmer in the details panel and live search.

### Fixed
- Descriptions were empty for official models.
- Sizes in MB were read as GB.
- "1 years ago" style wording; now "1 year ago".
- The details panel showed an error for missing models and old versions when switching models.

## 2026-08-26

### Fixed
- The model list came up empty after ollama.com changed its pages; reading the site works again, with all pages and every version of each model.

### Changed
- Updated Next.js to clear a security warning.

## 2025-09-10

### Changed
- Model data is now fetched live in the browser, with better logs and fewer requests at once.

## 2025-07-28

### Added
- First version: a searchable list of Ollama models with their details, read from ollama.com.
- Link to the GitHub repo and a screenshot.
