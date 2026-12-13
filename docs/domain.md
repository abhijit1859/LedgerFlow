# Accounting model

LedgerFlow records the platform’s perspective. Cash is an asset. Customer deposits and merchant payables are liabilities because the platform owes those funds. Assets equal liabilities plus equity. Debits increase assets and expenses. Credits increase liabilities, equity and revenue.

A business operation can generate multiple journals over time. Each posted journal groups at least two positive entries with equal debit and credit totals in INR. A ledger groups entries by account. Customer posted balance equals credits less debits. Available funds equal posted balance less active holds.

| Operation | Debit | Credit |
|---|---|---|
| Deposit ₹1,000 | Cash ₹1,000 | Customer ₹1,000 |
| Withdraw ₹100 | Customer ₹100 | Cash ₹100 |
| Send ₹200 plus fee | Sender ₹205 | Recipient ₹200 and revenue ₹5 |
| Capture ₹300 | Customer ₹300 | Merchant payable ₹300 |
| Settle ₹300 | Merchant payable ₹300 | Cash ₹300 |

Authorization reserves spendable funds. Cancellation or expiry releases the hold. Neither posts a journal in this model. Capture consumes the hold and posts the journal atomically. Clearing calculates obligations. Settlement fulfills them. Refunds return captured funds. Corrections append linked compensating journals subject to authorization and balance policy.

## Exercise

Start at zero. Abhijit, Rahul and Aman deposit ₹10,000, ₹5,000 and ₹8,000 respectively. Abhijit sends Rahul ₹2,000. Rahul sends Aman ₹1,500 and pays a ₹50 fee. Aman withdraws ₹3,000. Abhijit authorizes a ₹4,000 purchase and the merchant cancels it.

List accounts and journal lines. Calculate customer balances, cash and fee revenue. Show available funds before and after cancellation. Verify every journal balances and explain which operations affect only holds.
