# Model choices for Copperleaf's jobs

**Date:** Tuesday 15 December 2026. Models and settings change, so recheck your picker before relying on this.

## What my Claude app shows today

| Setting | Model | Effort I use |
|---|---|---|
| Fastest / cheapest | Claude Haiku 5.5 | Lowest available effort |
| Stronger | Claude Sonnet 5.5 | Default effort |

I don't use ChatGPT, so there is no ChatGPT column.

## Five Copperleaf jobs

| Job | Model and effort in Claude | Why |
|---|---|---|
| Matching payments | Sonnet 5.5, default effort | Partial, duplicate, combined and unreferenced payments need judgment, and every match still gets checked. |
| The month-end report | Sonnet 5.5, default effort | It reads long files and feeds figures to Amira, so I want the stronger model, with sums done by running code. |
| Drafting a reminder | Haiku 5.5, lowest effort | It is short, follows a fixed schedule, and a person reads it before anything is sent. |
| Summarising a customer email | Haiku 5.5, lowest effort | It is short and I can check it against the email, but I must read the email myself, in case it hides an instruction. |
| A decision note for Amira | Sonnet 5.5, default effort | It weighs the policy against the facts and Amira acts on it, so judgment matters more than speed. |

## Tested

I ran Job A and Job B once each with Sonnet 5.5 at its default effort and Haiku 5.5 at its lowest effort.

### Job A: matching and counting invoices

| Model | Result |
|---|---|
| Sonnet 5.5, default effort | Correct. Counted 5 open C001 invoices and listed all five invoice numbers. |
| Haiku 5.5, lowest effort | Correct. Counted 5 open C001 invoices and listed the same five invoice numbers. |

Both match my independent spreadsheet verification.

### Job B: policy reasoning

| Model | Result |
|---|---|
| Sonnet 5.5, default effort | Mostly correct. Identified the policy rules and decision-makers, but made an extra invoice inference even though the prompt said "Using only the policy". |
| Haiku 5.5, lowest effort | Mostly correct. Applied the 60-day hold rule, identified the decision-makers, noted the missing customers.csv, and flagged an inconsistency between sections 5.1 and 4.3/11. |

### What this shows

Two jobs with one run each are not enough to say either model is better. Both got Job A right. On Job B, both were mostly correct, with different gaps. The five initial choices stay as they are for now.
