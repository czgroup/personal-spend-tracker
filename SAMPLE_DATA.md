# Sample Data Guide

## Creating Your transactions.jsonl File

The dashboard reads a `transactions.jsonl` file where each line is a JSON object representing one transaction.

### Example File Structure

See `transactions.example.jsonl` (included in the repo, not tracked by git) for a sample file with 8 transactions.

### Transaction Format

```json
{
  "date": "2026-01-15",
  "account": "Bank-Current",
  "merchant": "SUPERMARKET",
  "amount": -45.32,
  "balance": null,
  "category": "Groceries",
  "auto": true,
  "notes": "",
  "confidence": 0.95
}
```

### Field Definitions

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `date` | string | ✅ Yes | Transaction date in YYYY-MM-DD format |
| `account` | string | ✅ Yes | Account name (e.g., "Bank-Current", "Bank-Credit") |
| `merchant` | string | ✅ Yes | Merchant/payee name |
| `amount` | number | ✅ Yes | Transaction amount (negative = spending, positive = refund/income) |
| `balance` | number/null | No | Account balance after transaction (optional) |
| `category` | string | ✅ Yes | Spending category (see categories below) |
| `auto` | boolean | No | Whether categorized automatically (true/false) |
| `notes` | string | No | Additional notes |
| `confidence` | number | No | Auto-categorization confidence (0.0-1.0) |

### Important Rules

**Amounts:**
- **Spending** = negative numbers (e.g., -45.32)
- **Refunds/Credits** = positive numbers (e.g., +25.00)
- **Income** = positive numbers (e.g., +3000.00)

**Categories:**
The dashboard expects standard category names. See the main README for the full list.

### Supported Categories

**Essential:**
- Housing
- Utilities
- Groceries
- Transport
- Education
- Insurance
- Healthcare

**Lifestyle:**
- Shopping
- Dining & Takeaway
- Entertainment
- Travel & Holidays
- Gym & Fitness
- Subscriptions
- Personal Care
- Hobbies

**Other:**
- Cash Withdrawals
- Gifts & Charity
- Payments to Persons
- Professional Services
- Bank Fees
- Miscellaneous

**Financial (excluded from spending totals):**
- Income
- Transfers
- Savings & Investments

### Creating From Bank Statements

#### Option 1: Manual CSV/Excel to JSONL

1. Export transactions from your bank as CSV/Excel
2. Convert to JSONL format
3. Ensure amounts are negative for spending

#### Option 2: PDF Parsing (Advanced)

If you have PDF bank statements, you can build parsers to extract transactions. Example tools:
- `pdftotext` (command-line)
- Python libraries: `pdfplumber`, `PyPDF2`

#### Option 3: API Integration (Most Automated)

Some banks offer APIs or services like Plaid/Teller that provide transaction data in JSON format.

### Testing Your File

1. Create a `transactions.jsonl` file
2. Add a few sample transactions
3. Load it in the dashboard
4. Verify:
   - All transactions appear in the table
   - Categories show in the pie chart
   - Monthly trend displays correctly
   - Sorting and filtering work

### Privacy Note

⚠️ **Never commit your real transactions.jsonl to git!**

The `.gitignore` is configured to block all `.json` and `.jsonl` files. Your financial data stays private and local.

### Example Workflow

```bash
# Clone the repo
git clone https://github.com/yourusername/personal-spend-tracker.git
cd personal-spend-tracker

# Copy the example file
cp transactions.example.jsonl transactions.jsonl

# Edit with your real data
nano transactions.jsonl

# Open the dashboard
open dashboard.html
# (then click "Load Transactions" and select transactions.jsonl)
```

Your `transactions.jsonl` will never be committed thanks to `.gitignore`.
