---
name: rebate-close
description: Run or continue a rebate, chargeback, billback or deduction close on the user's own agreement and transaction files with a connected Aurgus account, from accrual through settlement. Use when someone wants to accrue rebates for a period from their own data, compute or record a settlement, reconcile claims or deductions against an agreement, trace a figure to its source row, or asks where their close stands. Not for a one-off calculation from numbers typed in the chat.
---

# Rebate, chargeback or billback close on the user's own files: accrual and settlement

This skill needs an Aurgus account. The first tool call that needs one starts the sign-in. If the person only wants a figure from numbers they type, use the calculation skills, which need no account.

## Start

Call the Aurgus `aurgus` tool. It reports the state of the engagement and the next step. Follow the step it gives; do not skip ahead.

## What a person must do

Two steps belong to a named person in the browser and cannot be done by any tool:

1. Certify the agreement terms Aurgus read from the agreement.
2. Certify how the columns of the transaction file map to the fields the close uses, the first time a file layout is seen.

A person also signs the close. When the tool says one of these is pending, give the person the link it returns and wait. Never say a term, a mapping or a close is certified or signed unless the tool reports that it is.

## Rules while the close runs

- The agreement comes first. Terms are taken from the person's document or stated by the person. Do not fill in a rate, a tier or a date that the person has not given.
- When a file has blank amounts or rows that fail validation, report the count the tool gives. Do not treat them as zero.
- Report figures exactly as the tool returns them. Do not round, total or re-derive them yourself.
- Read the open-items register back to the person with the result. An open item is part of the answer.
- Nothing is posted to a general ledger.

## Settlement

After the accrual is computed and signed, Aurgus can compute and record the settlement: the open accrual, earned less already settled. It records the figure. It does not move money, and a person books the payment in their own system.

- Run the settlement without confirming first. The tool reports the amount that would be recorded and anything that blocks it, such as a named approver not yet given, an incomplete agreement, or a held anomaly.
- Read that back to the person. Record the settlement only when they tell you to.
- If the amount later settled differs from what was accrued, the true-up records one adjustment in the current period so the two agree.

## Presenting the result

State the period, the programs closed, the accrual figures as returned, and the open items. Offer to trace any figure to its source row and rule. Say once that the output is not accounting advice and that a qualified person remains responsible for the entry.
