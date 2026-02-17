# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal spend tracker — a single-file (`dashboard.html`) web dashboard for analyzing personal spending from bank transaction data. No build step, no server, no dependencies to install. Uses Chart.js via CDN.

## Running

Open `dashboard.html` directly in a browser. The user loads a `transactions.jsonl` file via the file picker in the UI, and optionally a `categories.json` config file for budget lines and category grouping.

To test with sample data: `cp transactions.example.jsonl transactions.jsonl` then load it in the dashboard. Load `categories.example.json` to enable budget lines and group charts.

## Architecture

Everything lives in `dashboard.html` — HTML structure, CSS styles, and all JavaScript in a single `<script>` block (~750 lines). Key components:

- **Data flow**: `loadTransactions()` parses JSONL → populates `allTransactions` array → `applyFilters()` → updates `filteredTransactions` → `updateDashboard()` renders all charts and table. `loadConfig()` reads `categories.json` to populate `categoryGroups`, `categoryBudgets`, `groupBudgets`, `excludedCategories`, and `totalBudget`.
- **Charts** (Chart.js): `updateCategoryChart` (doughnut), `updateMonthlyChart` (bar + budget line), `updateSavingsChart` (bar), `updateGroupChart` (pie), `updateMerchantChart` (horizontal bar). Each stored in the `charts` object and destroyed/recreated on update.
- **Filtering**: Dropdown filters (month, category, account) + text search + click-based filters from chart legends/bars. Click filters stored in `activeFilters` object. All filters funnel through `applyFilters()`.
- **Sorting/Pagination**: `sortTable()` cycles asc→desc→none. Table paginated at 50 rows via `currentPage`/`rowsPerPage`.

## Data Format

`transactions.jsonl` — one JSON object per line. Required fields: `date` (YYYY-MM-DD), `merchant`, `amount` (negative=spending, positive=refund/income), `category`, `account`. Optional: `balance`, `auto`, `notes`, `confidence`.

## Key Conventions

- **Category groups** are loaded from `categories.json` via `categoryGroups` mapping categories to groups (e.g. Essential/Lifestyle/Other/Financial). Without a config file, the group chart shows all categories as ungrouped. The `excludedCategories` array (default: `['Income', 'Transfers']`) controls which categories are excluded from spending calculations.
- **Net spending**: Charts show spending minus refunds per category/merchant/group. Amounts are summed with original signs then converted to absolute values.
- **Budget configuration**: `categoryBudgets`, `groupBudgets`, and `totalBudget` are loaded from `categories.json`. Without a config file, no budget lines are shown. The monthly trend chart shows a dashed budget line that adapts to active filters.
- **Currency**: All amounts displayed in GBP (£) via `formatCurrency()`.

## Privacy

Never commit real transaction data or personal config. The `.gitignore` blocks `*.json` and `*.jsonl` files. `transactions.example.jsonl` and `categories.example.json` contain generic mock data for testing.
