# Aurgus

Six skills and one remote server that let Claude compute a US GAAP figure instead of estimating it, and show the work.

## What you can ask

- "How do I account for a volume rebate from a vendor?" Aurgus states the treatment and the paragraph in ASC 705-20.
- "We paid a retailer $40,000 in co-op and the advertising was worth $25,000." Aurgus returns $25,000 of expense and a $15,000 reduction of revenue under ASC 606-10-32-26.
- "We paid a $12,000 commission on a 36-month contract. What is left on the balance sheet at month 14?" Aurgus returns $333.33 a month and a $7,333.33 asset under ASC 340-40.
- "Allocate a $120,000 contract across licence, implementation and support with standalone prices of $40,000, $55,000 and $45,000." Aurgus returns $34,285.71, $47,142.86 and $38,571.43 under ASC 606.
- "What is the lease liability on a 36-month lease, $3,000 a month in arrears, at 6%?" Aurgus returns $98,613.05, the right-of-use asset, and the period-by-period schedule under ASC 842.

These five need no account. Each result carries the math and the paragraph each step relies on. When an input is missing, Aurgus asks for it; it does not assume a discount rate, a standalone price or a benefit period.

With an Aurgus account you can also compute rebate, chargeback and billback accruals and settlements on your own files. Aurgus records the figures; it does not move money. A named person certifies the agreement terms and the data mapping in the browser and signs the close. Claude cannot do those steps for you.

## What is in this bundle

| Skill | Use it for |
|---|---|
| `rebate-treatment` | How a rebate, billback, chargeback, vendor rebate or commission is treated, with the citation |
| `rebate-close` | Accruals and settlements on your own files, with a connected account |
| `customer-payment-split` | Co-op, MDF, slotting and advertising allowances paid to a customer (ASC 606-10-32-26) |
| `commission-cost-amortization` | Capitalizing and amortizing a cost to obtain a contract (ASC 340-40) |
| `revenue-price-allocation` | Allocating a transaction price by standalone selling price (ASC 606) |
| `lease-liability-schedule` | Lessee lease liability, right-of-use asset and schedule (ASC 842) |

The bundle declares one remote MCP server, `https://mcp.aurgus.com/api/mcp`, operated by MyDeals Group LLC. It contains no hooks, no commands, no local programs and no other network destination.

## What it sends, and where

When a skill runs a calculation, Claude sends the numbers and the question for that one calculation to `mcp.aurgus.com`. For calculations made without an account, Aurgus computes the answer and returns it; it does not store the inputs or the result. It records that a tool was used: which tool, the date, and a session identifier if the assistant supplies one. The close on your own files requires you to sign in, and the files you upload are held in your own Aurgus workspace. The full statement is at https://aurgus.com/privacy/.

## What it does not do

It does not classify a lease, cover lessor accounting, decide whether promised goods or services are distinct, or estimate a standalone selling price. It does not cover income tax, sales tax, payroll or share-based payment. It never posts to a general ledger. Its output is not accounting advice; a qualified person remains responsible for the entry.

## Support

support@aurgus.com · setup guide: https://aurgus.com/connect/claude/

## Licence

MIT for the files in this repository. The Aurgus service is provided under https://aurgus.com/terms/.
