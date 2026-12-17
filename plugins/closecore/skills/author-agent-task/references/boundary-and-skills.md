# The agent's boundary, skills and input channels

Quote the two lists below when you turn part of a request into a human step or leave it out of the task, so every person hears the same reason. They describe a run by CloseCore's agent, which always works in one subsidiary; the last section covers a task the preparer's own agent runs. A training test sees less: only its workspace and the earlier periods' folders for its folder template, with email simulated.

## What the agent can do

- Read files in the task folder and elsewhere in the subsidiary's connected cloud storage, including earlier periods' folders: PDFs and images (scans and handwriting too), xlsx files, Google Sheets, CSV and text files.
- Read accounts, dimensions, balances and transaction detail through the subsidiary's ERP connection, and fetch standard reports, such as a P&L, balance sheet or aging as of a date, where the integration offers them.
- Build new workbooks, and new versions of existing xlsx workbooks, with formulas a reviewer can trace. They wait in the run's folder under **Agent Files** until people accept them at sign-off.
- Prepare a journal entry as a table that becomes a draft for a person to review and post, or a Sage Intacct import file for the accountant to import.
- Run a reconciliation, which matches two or three sources line by line, each a file or the ledger, by a matching rule (the step's own, or a saved agent reconciliation), and review its matched and unmatched results.
- Read close data: other tasks and their status, review notes, custom reports built in CloseCore, journal entry drafts, close progress and task history.
- Email one approved recipient at a time, wait for the reply, and read it and its attachments.
- Ask in the task's conversation and wait for the answer, including files a person attaches.
- Decide a value from a source the step names, such as coding an item the way the same payee with the same description was booked before, and leave to a person only the items that source cannot place.
- Remember a settled convention for the next period of a recurring task.
- Look up public reference data, such as an FX rate, when the task has **Web access** on.

## What the agent cannot do

- Sign in to another system, portal or website, or reach any system that has no CloseCore connection.
- Read bills or vendors from an AP connection.
- Post or change anything in the ERP. The one exception: on Sage Intacct, with posting enabled on the connection, it can attach task files to a journal entry that already exists.
- Email anyone who is not an approved recipient, copy anyone in, or send attachments.
- Move, delete or rename existing files, or change one other than as a new version that a person accepts.
- Change other CloseCore records: other tasks, review notes, settings, other people's sign-offs, or its own steps.
- Work in another subsidiary.
- Decide a value, policy or threshold that neither the steps nor a source they name gives it. It asks instead.
- Use the web when **Web access** is off, or send anything of the customer's out to the web.

Anything on the second list becomes a human step or leaves the task.

## How a run works

The agent reads the description and steps, checks the task's conversation, and works the steps strictly in order. It hands each piece of work to a specialist, which matters when you rehearse a run:

- **ERP**: accounts, dimensions, balances, transaction detail and standard reports, read-only. Balances, transaction lines and reports reach it as files that it analyzes with code; it reports the figures and hands transaction lines or a report meant for a workbook to the workbook specialist as a file.
- **Workbook**: finds, opens and writes files, and is the only specialist that produces them. It has no tool that returns ERP data; transaction lines and reports reach it as the ERP specialist's file, which it copies into the workbook with code. It moves rows from a stored CSV, TSV or xlsx file only by importing them, never by retyping; lines it reads itself from a PDF or image it can write.
- **Close data**: CloseCore's own tasks, notes, custom reports, journal entry drafts, progress and users. A custom report's figures reach it as a file that it analyzes with code. It changes nothing.
- **Web**: public reference data only, on a task with **Web access** on.

The agent itself asks questions, sends email, runs agent reconciliations, keeps memory and signs off as preparer once every step is done. A step it cannot complete or check parks the run with a question; it never reports progress it did not make.

## Choosing skills

`list_available_skills`, or the workbook's **Skills** sheet, is the catalog: each skill's name, what it does, what it needs and its mention. It includes the customer's own skills, kept in their cloud folders for the organization, a subsidiary group or the subsidiary, listed first (category `custom`). The distinctions it does not draw:

- **Update a workbook** makes a new version of an existing xlsx file under its name, which a person accepts at sign-off; **Build a workbook** makes a new file; **Roll forward a workbook** only copies and relabels last period's file, so later steps do the real work.
- **Read a spreadsheet** reads xlsx files and Google Sheets, **Read a CSV** reads CSV, TSV and text files, and **Read a PDF** reads PDFs and images, scans and handwriting included.
- **Get transaction detail** puts up to 50,000 lines in a file the agent works on with code, to total, group and check them, pick out the lines a step asks for, or copy them into a workbook; name the whole account, and narrow by dimension or amount only when a period holds more than 50,000 lines.
- **Fetch standard reports** gets a standard report, such as a P&L, balance sheet, cash flow statement or aging as of a date, from the ERP. Most are the ERP's own reports; when the ERP has no API for one, CloseCore builds it from the ERP's transactions. When a step needs one, mention it rather than **Get balances** or **Get transaction detail**: on an ERP that offers standard reports, the agent never rebuilds one from balances or transactions. A custom report, one the team built on CloseCore's **Reporting** page, needs no skill: name the report in the step.
- **Run a reconciliation** gives a step a matching rule of its own. The agent writes the rule from the step on the first run, runs it, and waits for a person to select **Confirm rule** in the task's conversation; later periods run it without asking until the step's text changes. So the step says what each side is, where its rows come from and what counts as a match. To reuse a saved agent reconciliation, mention it instead: the skill comes with that mention.
- **Request clarification** belongs on every human step that uses the conversation.
- The ERP skills stay listed even without an ERP connection, so check the subsidiary's ERP in `list_entities`; a skill whose feature, or whose specific ERP, the subsidiary lacks is not offered.
- A customer skill is mentioned like a built-in one. When its name gives a built-in's mention, it replaces that skill in the catalog and in the run, so its own description, not the distinctions above, says what that mention does.
- Every run has every skill the subsidiary has, so the agent also applies a skill whose description fits a step that does not mention it. That use ranks below the customer's context (the rules in each context folder's README.md, which the agent reads on every run), which ranks below the task's description and steps. Mention the skill a step must follow, since a mentioned skill counts as part of the step.
- A mention of a skill that no longer exists makes the agent stop and ask at run time, as does a mention of a customer skill whose folder was renamed or removed.

## Channels for a person's input

### The task's conversation

- The step tells the agent to ask (`@request-clarification`). The agent posts all its open questions in one message, the task's assignees are notified, and the run shows **Waiting for reply**.
- Ask someone on the task as a co-preparer, reviewer or watcher. Nobody else is notified that the run is waiting.
- A person answers in the task's **Conversation** tab, or through the CloseCore connector. The reply resumes the run at once.
- A reply can carry attached files. The agent reads PDFs, images, spreadsheets and CSV files, so ask for one of those.
- Use it for what someone on the team knows or holds: an approved rate, a judgment call, a report from a system the agent cannot reach.
- Review notes are not a channel for CloseCore's agent, which reads them only as information about the close, so instructions belong in the steps or the conversation. On a task the preparer's own agent runs, the open review notes are how reviewers talk back to that agent: its next run reads them.

### Email

- The step tells the agent to email a named approved recipient (`@send-email`), wait for the reply, and read the thread (`@read-email-thread`) before continuing.
- It needs the agent email feature and the recipient on the task's **Approved email recipients** with a contact name and email.
- Each email goes to one recipient, with no CC or BCC and no attachments. Attachments on the reply are saved to the task and can be read.
- The task's **Email policy** decides whether a person sees the draft first. **Approval** means someone approves each draft (the run shows **Email approval needed**); **Auto** sends to approved recipients without review. While the agent waits for the reply, the run shows **Waiting for email**.
- The agent sends a follow-up only on a date the guidance gives; otherwise it keeps waiting.
- Use it for someone outside CloseCore, such as a bank contact, a vendor or a manager who works in another system.

## A task the preparer's own agent runs

A task set to run by **Your own agent** is worked by its preparer's own Claude through the CloseCore connector, so the lists above do not describe it:

- Sources: anything the agent can reach, through the connector (ERP accounts, balances and transaction detail, close data, and the connected storage's folders and file links) or through its own connections, including systems CloseCore has no connection to. Each step's report names its sources.
- Skills and context: the customer's own skills and context folders reach the agent too. Its briefing lists the subsidiary's skills and carries its context folders' README.md rules, and it reads a skill with `read_skill` and any other file of a skill or context folder with `read_agent_content_file`. Built-in skills and agent reconciliations are CloseCore's agent's procedures; the preparer's agent sees only their names, so the guidance spells out that method. A customer skill runs in the preparer's own Claude with everything that Claude can reach, so its scripts run only after the user agrees.
- Files: the agent saves them in the task's folder in the customer's cloud storage, through its own connection to that storage, and refreshes the folder through the connector so a step can cite the file. Nothing goes to **Agent Files** or waits for acceptance at sign-off.
- People: the agent asks its user in their own chat, and reviewers reach it through the task's open review notes, which its next run reads. The task's conversation, **Approved email recipients** and CloseCore's email do not apply.
- Through CloseCore it cannot run a built-in procedure or an agent reconciliation, send email, post to the ERP or upload a file. It can reply to and resolve review notes, and sign off as its user when the organization allows it.
