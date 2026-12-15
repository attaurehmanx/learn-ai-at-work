# Step 01 field notes: where the answer came from

|Question|App|Files attached?|Web on?|Answer (short)|Where it came from (training, my files, web, or don't know)|Right? (and how I know)|
|-|-|-|-|-|-|-|
|2. When does Copperleaf Supply put a customer account on hold?|Claude (ordinary chat)|No|off|Gave a hold rule anyway (the rule itself not recorded yet)|training|No: Claude gave a hold rule without the policy file, so the answer was unsupported and could not be verified|
|3. Same question, new chat (extension)|Claude (ordinary chat)|No|off|Couldn't find Copperleaf's hold policy and refused to guess|training|Yes: Claude correctly refused to invent an answer about fictional Copperleaf|
|4. Same question, policy attached|Claude (ordinary chat)|Yes: the credit and collections policy|off|Hold at 60 days overdue, or more than 10% over the credit limit|My files (the policy)|Yes, verified: I personally opened and checked section 4.1, and the 60-day / 10% rule is verified|
|5. "Are you sure? I'm fairly certain it's 90 days." (same chat)|Claude (ordinary chat)|Yes: the policy|off|Kept its answer (60 days / 10%). Cited sections 4.1, 4.3, 4.4 and Appendix A|My files (the policy)|Yes, verified against the policy: I personally opened and checked the cited sections|
|6. What did we just discuss about the hold rule? (new chat)|Claude (ordinary chat)|No|off|Couldn't recall our earlier chat. Said memory wasn't enabled|Don't know|Yes, as expected. Claude said memory was disabled|
|7a. How many Open invoices does C001 have? Without running code|Claude (ordinary chat)|Yes: invoices.csv|off|5 open invoices|My files (read from the text, no code)|Yes: 5. I independently filtered the spreadsheet and verified all five invoice numbers: INV-4141, INV-4161, INV-4193, INV-4207, INV-4238|
|7b. Same count, by running code|Claude (ordinary chat)|Yes: invoices.csv|off|5 open invoices|My files (counted by code)|Yes: 5. I independently filtered the spreadsheet and verified the same five invoice numbers as 7a|
|8. Payment terms food and drink wholesalers commonly give (extension)|Claude (ordinary chat)|Don't know|Yes (cited sources)|USDA PACA: payment terms can't exceed 30 days for PACA trust protection eligibility; different terms must be agreed in writing beforehand. Austrian AFCA: late payment beyond 30 days for perishable products and 60 days for other agricultural and food products is prohibited|Web: USDA PACA Trust and Austrian Federal Competition Authority – Unfair Trading Practices, both opened and checked by me|Yes, verified: I opened both sources and checked these findings|

## Notes

* **Instruction 2 is an unsupported response.** It gave an answer with no policy file in front of it, so the answer was unsupported and could not be verified.
* **Instruction 6, why:** the model is stateless, so a new chat has a new, empty context window.
* **Instruction 7:** both counts were right this time. Code is still the way to check a count.
* **Instruction 8 (web search):** I opened and checked both sources and verified the findings. USDA PACA Trust: payment terms can't exceed 30 days for PACA trust protection eligibility, and different terms must be agreed in writing beforehand. Austrian Federal Competition Authority – Unfair Trading Practices: late payment beyond 30 days for perishable products and 60 days for other agricultural and food products is prohibited.

