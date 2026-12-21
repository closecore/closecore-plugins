---
name: author-agent-task
description: Use whenever an agent task's description or steps are written or revised, including automating work people do by hand today, for an import workbook or for a direct save through the CloseCore connector. Covers the interview, human steps, skill mentions, test runs and the agent's limits. Not for checklist or reconciliation rows and not for running tasks.
---

# Author a CloseCore agent task

Unless a task is set to run by **Your own agent**, CloseCore's agent is the preparer on every run of an agent task. It works the steps strictly in order through specialists that read the ERP, work with files, read close data or (with web access on) look up public reference data, and asks in the task's conversation instead of guessing; people sign off before its files reach their work folder. For a task its preparer's own agent runs (`run_by: own_agent`), "Steps for the preparer's own agent" below takes the place of the skill mentions and input channels the sections before it describe.

This skill writes the description and steps and hands them back; it saves nothing. `references/boundary-and-skills.md` holds the boundary, the skill distinctions and the input channels, and `references/archetypes.md` the human-step phrasing and six skeletons.

## Before drafting: look up the customer's setup

Through the connector, call:

1. `get_connection_context` and `list_entities`: the organization, the subsidiary and its ERP.
2. `list_available_skills` with the subsidiary's `entity_id`: its skills and mention tokens, the customer's own skills first. For a task the preparer's own agent runs, only the customer's own skills (category `custom`) apply.
3. `list_task_folders`: the task folders, and which are restricted.
4. `list_agent_tasks` for the period (slug from `list_periods`): existing tasks to borrow from and not duplicate.
5. `list_assignable_users`: who can prepare or review, by email.
6. `list_accounts`, when a step touches accounts, and `get_account_balances` or `get_balances_by_dimension` to see their size and split. Transaction lines come back inline through the connector, so pull detail only for a narrow slice (a few days, one location or one vendor) when a question needs it; a run pulls up to 50,000 lines into a file.
7. `search_storage` for each input file: its name, folder and the earlier periods it appears in.

Live sources (the connector's skill list, the workbook's **Instructions** and **Skills** sheets, the app's preview) win over the reference files. Without a connection, say so, draft from the **Skills** sheet and the person's answers, and mark every customer-specific value as one to confirm.

The connector returns a file's name and link, not its contents; you read a file only when the person attaches it. CloseCore's agent opens the subsidiary's cloud storage itself during a run, so for a task it runs, a file's name and folder are enough to draft from, and a test run in a training workspace shows what the file holds. To read a file yourself, such as last period's workpaper, give the link `search_storage` returned and ask the person to attach it; ask for files you can link this way or that the person names.

## Start from the outcome

The person's outcome is the spec: what the task produces, what they do with it, and which judgments the agent makes on the way. Ask for it in their words first.

Then ask whether they have an example: a workbook of tasks they like, a task they run (for an edit, the task itself), or a before-and-after of a fixed task. Match its detail, names and conventions over the archetypes; their stated or remembered preferences win over this skill's defaults, so offer to remember new ones.

A finished workpaper is evidence of how someone reached a result, not a spec for the task: it can hold work done in systems the agent cannot reach and tabs carried over from earlier months. Take from it the sources, matching rules and kinds of items the outcome needs. Its individual items (each reconciling item, and the receipt, bill or invoice behind it) are examples of those kinds: the agent meets each period's items during the run and asks about only the ones its sources cannot place, so drafting needs no support for any one item, and an item's documents have no link to give, so each request would send the person searching. When the outcome depends on where a figure came from, ask for its source (a report, a system or a person) rather than the documents behind it. Where the outcome asks for less than the workpaper does, or for something different, the outcome wins. A task's review notes record each period's open items (a pending reimbursement, a bill awaiting approval): the agent lists such items in its report, and they add no inputs to the task.

## The interview

Ask these in one message, proposing answers the lookups already give; for an edit, only those the change touches:

1. The deliverable and where it lands: a new workbook, a new version of an existing workbook, a journal entry (in a format from "Journal entries" below), an email, or a conclusion in the conversation.
2. The inputs and where each lives: a file in the task folder or elsewhere, ERP data, an email someone sends, or something only a person knows.
3. For each input the agent cannot fetch, who supplies it and how: in the task's conversation, or by email to a named recipient.
4. For each judgment the agent makes, such as coding an item or classifying a difference: the source it decides from (rules kept in the workbook it rolls forward, a coding list, how the same item was booked before) and what happens to an item that source cannot place.
5. The checks that make the result right (totals that tie, ranges, counts) and what happens when one fails (usually, block the step and describe why).
6. Who reviews, how often the task recurs, and when it is due.
7. Who runs it: CloseCore's agent or, where the organization has the option, the preparer's own agent (and then which person prepares it). This is fixed once the task is created, so for an edit it is already decided.

Non-ERP data is not automatically manual: files in connected cloud storage, last period's workbook and emailed replies are within reach, so check before making an input a human step. Take policy, tolerances, recipients and file names from the person or from what the lookups return, and ask for the rest. A judgment with a named source is an agent step that decides from that source and leaves to a person only the items the source cannot place, so the person settles those items rather than writing a full rule set up front.

Keep the task as small as its outcome. Its inputs are the ones the deliverable cannot be produced without; for a reconciliation, that is the two sources it ties, such as the statement and the ledger. The documents behind single transactions (receipts, bills, reimbursement reports) belong to the processes that recorded those transactions, and join the task only when the person makes them part of the outcome. When a step needs a person's judgment on an item, it asks for the decision itself, such as the account and department to book it to, and shows the item's date, amount and description; the person chooses what to look at to answer.

## Journal entries

When the deliverable is a journal entry, offer the person each format `list_available_skills` lists, on equal terms and on Sage Intacct too, unless their preferences already pick one:

- A **journal entry table** (`@prepare-je`) on a sheet of the task's workbook becomes a draft in CloseCore that a reviewer completes and posts to the ERP. It can hold a line the agent could not code, with those cells left open for the reviewer, and cannot be posted until they are filled in.
- A **Sage Intacct import file** (`@prepare-intacct-je-import`) is a CSV the accountant imports in Intacct. Every line needs an account, so the items the agent could not code are listed beside the file.

### Coding that books an entry

Keep a coding step general and let the run bring each period's odd cases to a person: an open cell or a flag always reaches someone, while a wrong coding can pass review unnoticed. A step that codes items for an entry follows these rules:

- **Evidence for each item.** A source codes an item only when it holds that same item, booked one way every time: the same payee with the same description, in the entries the step names (for a bank account, that account's own entries). A catch-all such as "everything else goes to receivables" is a guess: write one only when the person states it as their policy.
- **Other systems first.** Name the journals and systems that post to the account, such as a bill-pay sync, AP, payroll or a card provider (the account's detail shows them). The task leaves their items to them, lists any not yet in the ledger as open, and sends an item that only might be theirs to a person.
- **Open when unsure.** An item no source codes, one two sources code differently, or one that looks unusual even though a source codes it (a possible duplicate, a first-time payee, an amount far outside the usual range) goes on a journal entry table with its account and dimensions left open and filled yellow, and the step summary lists it with the coding the agent would suggest. With an import file, the item stays out of the file and the summary lists it. An item that may not belong on the entry at all stays off it and goes to a person. When the person would rather answer each period's questions before the entry is drafted, the step asks in the conversation instead.
- **Rules in the workbook.** Suggest a **Coding rules** sheet in the workbook the task rolls forward each period: the agent codes from it first and adds the rules each period settles, so people read and correct them in one place.

## Two kinds of step

**An agent step**: the agent does the work, with the CloseCore skills it relies on named in the guidance. Anything on the agent's "cannot" list becomes a human step or leaves the task; quote the boundary in `references/boundary-and-skills.md` so everyone hears the same reason.

**A human step**: a person supplies what the agent cannot fetch. Place it before the step that uses it and phrase it with a template from `references/archetypes.md`: what to request from whom, to ask and wait, and how to check the answer. A human step written as an instruction to a person ("The controller uploads the statement") may not park the run, because nothing in it tells the agent to ask, wait and check the answer. Name its channel: the task's conversation (`@request-clarification`; the run shows **Waiting for reply** until someone answers), or an email to one approved recipient (`@send-email`, then `@read-email-thread`).

Review and approval are not steps; the final sign-off covers them. Steps run strictly in order; the agent never reorders them and skips one only with a person's say-so. So: input checks first, human steps before the steps that need them, the deliverable last. A step phrased as verification ("Confirm the trial balance ties") checks evidence and never does the work, so never phrase work as a check.

## Write the guidance

Each agent step's guidance covers, without repeating the title:

- **Inputs and scope**: each source by a meaningful name and how to pick this period's version ("the bank statement PDF for the task's period in the task folder"), plus the accounts, sheets or columns that matter. Use the task's period, never a test month, and no document IDs, links or folder paths: each period runs in a new folder.
- **Method and business rules**: calculations, matching rules, exclusions and tolerances, as the person stated them.
- **Output and completion check**: what the step leaves for the next step or the reviewer, and the check showing it is done.
- **Exceptions**: when to flag a finding and carry on, and when to stop and ask.

A step can mention several skills, and a summary or reasoning step none. In a workbook, copy the mention from the **Skills** sheet's **Mention to copy** column (`@slug`, lowercase), keeping any full `@[Name](agent-rec:slug)` token whole, with no backticks or leading apostrophe (whatever the **Instructions** sheet suggests), which stay as text. A capital letter, a typo, or a letter, digit, hyphen or underscore touching the mention leaves it plain text, with no error. Through the connector a bare `@slug` stays plain text: use the `mention` token `list_available_skills` returns, and for an agent reconciliation, which no tool lists, build `@[Name](agent-rec:slug)` from its name and slug, which an existing task's steps, a **Skills** sheet or the person (on **Agent Reconciliations**) can give.

A customer's own skills, kept in their cloud folders, are mentioned like the built-in ones, and one whose name gives a built-in's mention replaces it. Every run has every skill the subsidiary has, so the agent also applies a skill whose description fits a step that does not mention it, but that use ranks below the customer's context (the rules in each context folder's README.md, which the agent reads on every run), so mention the skill a step must follow.

Guidance configures nothing: a recipient, web access or a trigger written there also goes into the settings. When editing, keep unrelated instructions, the person's decisions and existing mentions as they are. Limits for every task: 1 to 30 steps, a title on each step of up to 300 characters, guidance of up to 3,000 characters, a description of up to 3,000 characters (300 for a training draft), and no HTML. The description's first line is the task's name in notifications and, cut to 60 characters, its folder under **Agent Files**, so keep that line short.

For a direct save with a separate title and briefing, pass the title, a newline, and the
briefing together in `description`. New tasks show the full briefing. Pass
`collapse_description: true` to `save_agent_task` only if the user asks to show just the
title initially. A run always receives the entire briefing.

## Steps for the preparer's own agent

A task set to run by **Your own agent** is worked by its preparer's own Claude through the CloseCore connector, from the preparer's own chat. The steps are its briefing, so write them for that agent:

- Mention only the customer's own skills (category `custom` in `list_available_skills`). The preparer's agent loads one with `read_skill` before its step. Built-in skills and agent reconciliations are CloseCore's agent's procedures, and the preparer's agent sees only their names, so write that method out instead; drop those mentions when you adapt an archetype.
- Any data source is fair: what the CloseCore connector reads (ERP balances and detail, close data, the connected storage's folders) and whatever the agent reaches through its own connections. Name each source, so its reports can say where each figure came from.
- A human step says what the agent asks its user in the chat and how it checks the answer. These tasks have no conversation in CloseCore and send no email from it.
- Files the task produces go in the task's folder in the customer's cloud storage, and the agent refreshes the folder through the connector. Nothing waits under **Agent Files** for acceptance.
- The preparer is a person, and the task always starts manually, with no web access or email settings; of the defaults below, only the human reviewer applies.

When the preparer's agent already does the work with a method of its own (scripts, a rules file, a pipeline), the task wraps that method instead of restating it, so the two cannot drift apart:

- Each step names a stage of the method, what the stage leaves behind, and what its report shows: the source of each figure and the checks it passed.
- Suggest moving the rules a reviewer should be able to read (policies, thresholds, rulings people have made) into a customer skill or a context folder's README.md, which the steps name. The method's code stays with the agent.
- The deliverables go to the task's folder, in place of wherever the method saves them today.
- An agent that runs unattended has no one in its chat to answer a question. Its human steps report the step blocked with the question, and a reviewer answers in a review note on the task, which the next run reads.

Rehearse the run the same way, naming each step's source and where the agent would ask its user. `references/boundary-and-skills.md` says what else changes for these tasks.

## Rehearse the run

Before handing back, narrate the run, two or three lines per step: which specialist acts, or the agent itself for the conversation and email, and with which skill; the inputs and where each comes from; what the step leaves behind; and where the run would park (**Waiting for reply**, **Email approval needed**, **Waiting for email**, or a step blocked by a failed check). Rewrite or split any step the narration cannot explain. An input the deliverable needs with no source is a missing human step; an input it can do without leaves the task.

For a task CloseCore's agent runs, questions about the data itself (what a file holds, whether the ledger ties, how many items fail to match) go to a test run, which answers them from the real files and ledger. Put to the person only what a test cannot show, such as a policy or a judgment call.

## Defaults to suggest, not impose

Suggest each once; drop it when the person works differently, since their safeguards may live outside CloseCore:

- A human reviewer with a due date.
- **Email policy** set to **Approval** until the task has earned trust.
- **Web access** off unless a step needs public reference data.
- A **Manual** start for the first period, so a person starts and reviews the first run before a date or email trigger takes over.
- A test in a training workspace before the first live run, while the task is still being shaped and before its template row exists; never publish a draft duplicating a template task, which would create a second recurring task.

## Hand the steps back

Return to the skill that called you:

1. The description: the objective and deliverable, as the agent's assignment.
2. The numbered steps, each with a title and guidance.
3. Suggested settings: who runs it (and, for the preparer's own agent, the preparer), folder, reviewer and due date, frequency, dependencies and, for CloseCore's agent, start mode, web access, approved email recipients (name and email) and email policy.
4. Each human step with its channel and, for email, its recipient.
5. Anything still to confirm with the person.
6. The questions a test run should answer, and a test period whose inputs exist.

Reached directly, continue with the `author-import` skill for a workbook or the `manage-close` skill for a direct save or a test run.
