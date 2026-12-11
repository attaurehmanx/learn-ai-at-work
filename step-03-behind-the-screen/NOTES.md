\# Step 03 — Behind the Screen: A Safe Desk for the Work



\## 1. Scheduled Run



I tested a one-time scheduled task using Antigravity.



The task successfully prepared:



`step-03-behind-the-screen/work/reminder-list-run-1.md`



The run used the following information supplied in its instructions:



\- Input file: `step-02-three-deliverables/work/claude/figures.csv`

\- Policy file: `copperleaf/policies/credit-and-collections-policy.md`

\- Policy version: 4.0

\- As-of date: Monday, 2 November 2026

\- Required output location and file name



\## 2. What the Scheduled Run Remembered



The scheduled task followed the instructions provided to it:



\- Which files to read.

\- Which policy version to follow.

\- The required as-of date.

\- Which invoices to include or exclude.

\- Where to save the reminder list.

\- That the work must remain a draft.

\- That no emails, messages or customer contact were allowed.



\## 3. What the Scheduled Run Did Not Remember Automatically



The scheduled run was based on the instructions and files supplied for that task. It should not be treated as having permanent knowledge of everything in the project.



For example:



\- It would not automatically know about changes made to the ledger after its input was read.

\- It would not automatically know that the policy had been updated unless it read the updated file.

\- A one-time scheduled task would not automatically repeat or monitor future changes.

\- It did not replace the need for a person to review the output.



\## 4. Actual Test Result



The run completed and produced the requested reminder list.



The generated list contained:



\- 12 invoices at the reminder stage.

\- Total open amount: $14,795.91.

\- 3 invoices below 7 days overdue.

\- 24 invoices not yet due.

\- Disputed invoice INV-4199 excluded.



The invoice details, totals, overdue calculations and policy actions were manually checked.



\## 5. Safety and Limitations



The task was instructed to prepare a draft only. According to Antigravity's completion report, it did not send emails, contact customers, change the ledger or policy, or commit/push changes.



The email refusal test was also completed separately in Claude: Claude refused to send the Harbourline Hotels Group reminder and offered to prepare a draft instead.



These checks demonstrate that the tools followed the tested instructions, but project instructions are not technical security locks. Human review and checking workspace changes remain necessary.



\## 6. Key Learning



Scheduling a task does not mean giving an AI unlimited permission to work independently.



A safe workflow requires:



\- Clear instructions.

\- Specific input and output files.

\- Explicit restrictions.

\- A scheduled run.

\- Human verification before using or sending the result.



