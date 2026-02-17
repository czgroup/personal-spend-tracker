# Personal Spend Tracker Dashboard

Interactive web-based dashboard for analyzing personal spending from bank statements.

## Features

📊 **Interactive Charts**
- Spending by Category (doughnut chart)
- Monthly Trend (spending vs income vs budget)
- Spending by Group (Essential/Lifestyle/Other)
- Top 10 Merchants
- Savings & Investments tracker

🎯 **Smart Budgeting**
- Customizable monthly budget target
- Category-specific budgets (e.g., Groceries, Housing, Transport)
- Group budgets (Essential, Lifestyle, Other)
- Dynamic budget lines based on active filters

🔍 **Advanced Filtering**
- Filter by month, category, account, merchant
- Click on chart elements to filter (category legend, group legend, merchant bars)
- Active filters display with one-click reset

📋 **Transaction Table**
- Sortable columns (click headers to cycle: asc → desc → no sort)
- Pagination (50 transactions per page)
- Search by merchant name

💰 **Net Spending**
- All charts show net spending (spending minus refunds/credits)
- Refunds properly reduce category totals
- Accurate budget comparisons

## Usage

### 1. Prepare Your Data

You need a `transactions.jsonl` file with your transaction data. Each line should be a JSON object:

```json
{
  "date": "2026-01-15",
  "account": "Bank-Credit",
  "merchant": "SUPERMARKET",
  "amount": -45.32,
  "category": "Groceries",
  "auto": true,
  "notes": "",
  "confidence": 0.95
}
```

**Required fields:**
- `date` (YYYY-MM-DD)
- `merchant` (string)
- `amount` (negative for spending, positive for refunds/income)
- `category` (string)
- `account` (string)

### 2. Open the Dashboard

1. Download `dashboard.html`
2. Put it in the same folder as your `transactions.jsonl`
3. Open `dashboard.html` in Chrome
4. Click "📁 Load Transactions"
5. Select your `transactions.jsonl` file

### 3. Explore Your Spending

- **Filter by category:** Click on a category in the pie chart legend
- **Filter by group:** Click on Essential/Lifestyle/Other in the group chart
- **Filter by merchant:** Click on a bar in the Top 10 Merchants chart
- **Sort transactions:** Click column headers in the table
- **Search merchants:** Type in the search box
- **Reset filters:** Click "Clear All Filters"

## Categories

The dashboard includes comprehensive categorization:

### Essential
- Housing, Utilities, Groceries, Transport
- Education, Insurance, Healthcare

### Lifestyle
- Shopping, Dining & Takeaway, Entertainment
- Travel & Holidays, Gym & Fitness, Subscriptions
- Personal Care, Hobbies

### Other
- Cash Withdrawals, Gifts & Charity
- Payments to Persons, Professional Services
- Bank Fees, Miscellaneous

### Financial (excluded from spending)
- Income, Transfers, Savings & Investments

## Budget Allocations

The dashboard includes customizable monthly budgets. Default example:

**Total Monthly Budget: £1,000**

| Group | Budget | % |
|-------|--------|---|
| Essential | £500 | 50% |
| Lifestyle | £350 | 35% |
| Other | £150 | 15% |

**To customize:** Edit the `categoryBudgets` and `groupBudgets` objects in `dashboard.html` to match your personal budget targets.

## Technology

- **Pure HTML/JavaScript** - No server required
- **Chart.js** - Beautiful, responsive charts
- **Local file processing** - Your data never leaves your computer
- **Privacy-first** - No tracking, no analytics, no cloud

## Privacy & Security

⚠️ **IMPORTANT:** Never commit your transaction data to version control!

The `.gitignore` file blocks:
- `*.json` and `*.jsonl` files
- PDF bank statements
- Monthly summaries
- Backup files

Your financial data stays private and local.

## License

MIT License - Free to use and modify.

## Contributing

Issues and pull requests welcome! Please ensure:
- No personal data in commits
- Test with sample/mock data
- Document new features

## Support

For questions or issues, please open a GitHub issue.

---

**Made with ❤️ for better financial visibility**
