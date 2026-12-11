# Copperleaf receivables desk

For Rosa, Finance Manager. Describes the setup as Claude saw it on 10 December 2026.

## Where the work runs

- **This project:** you brief Claude, and it works on the files in the clone on my computer.
- **My computer:** the files stay in the folder below. The AI model itself runs on Anthropic's servers, so the text of any file Claude reads is sent there.
- **Borrowed cloud desk:** a temporary computer in the cloud. It cannot open the folder on my computer unless it is given a copy or a connection. It is cleared when the job ends, so anything worth keeping must first be saved somewhere lasting.

## What it can reach

- **Folder:** `D:\giaic_bootcamp\learn-ai-at-work` (the whole clone, including `copperleaf/`). Claude can read, create, overwrite and move files there.
- **Connectors seen:** Filesystem (that folder), Claude Docs (online documents) and Visualize (pictures and charts in the chat). No email, messaging or banking connector is visible.
- **Also available:** web search and web page reading, publishing web pages (artifacts), and Claude's own cloud computer, which has limited internet access.

## What it may never do

From the instructions I gave Claude:

- Send, email, message, pay or delete anything, or contact a customer. It may only draft, in the step's `work/` folder. If a task seems to need one of those actions, it stops and asks.
- Commit or push. I review, commit and push in GitHub Desktop.
- Change any `README.md` or anything in `copperleaf/`.

It must also tell me its plan before a big job, and what a thread will do before starting one, then wait for my go-ahead.

These are instructions, not locks. Claude's file access would still allow changes in the folder, so I check **Changes** in GitHub Desktop.

## Who signs

**Our desk rule:** Rosa signs before anything goes to a customer.

What `copperleaf/policies/credit-and-collections-policy.md` (version 4.0) says:

- **Section 5.3:** no tool may send a reminder automatically. A person reads and sends every customer message.
- **Section 10.4:** the person who uses AI-prepared work checks it and stays responsible for it.
- **Section 11:** for the 45-day final notice, the Credit Controller drafts and the Finance Manager signs and sends.

These sections do not by themselves require Rosa to sign every customer message. Section 5.1 gives the 7-day and 21-day reminders and the 35-day call to the Credit Controller. Rosa's signature on everything is therefore a stricter desk rule than the cited sections.
