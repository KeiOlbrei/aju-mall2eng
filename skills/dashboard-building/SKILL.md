---
name: dashboard-building
description: Build or update a dashboard or any other page that shows data (an artifact, a tracker, an overview, a table as a page). Use whenever the user says "make a dashboard", "make a page that shows …", "make an overview of …", "update the dashboard", "update the page", "track the status of …", or when you are about to build an artifact with real data in it. First a skill goes into the brain, then the page. No database is created on Claude's servers; anything that has to be remembered goes into the user's own document storage (Google Drive, OneDrive or similar).
---

# Dashboard building skill

This skill says **how** a page with data gets made. For each actual page (for example a client
journey, sales, projects) you write a **separate skill**, and the page is rebuilt from that skill
every time. The principles are Kei Olbrei's: her participant dashboard, updated every morning, is
built this way.

## Three rules

1. **First the skill, then the page.** Before you build a page, write a skill into the brain:
   `skills/<page-name>/SKILL.md`. It says where the information comes from and how the page is
   made. The page is the skill's output, not a thing of its own. Without the skill, the next chat,
   another AI or a morning automation won't know how to update the page.
2. **Information is taken from the sources every time.** Calendar, mailbox, bank, call
   transcripts, brain files, spreadsheets: the skill says which sources, and they are read again on
   every update. Don't type data into the page by hand or from memory.
3. **No database on Claude's servers.** Don't use the artifact database or any other storage on
   Claude's side. Only Claude can see data kept there, another AI (ChatGPT etc.) can't reach it,
   and moving it is hard. If something has to be remembered that the sources don't give every time
   (for example what the user said in a chat, decisions, who was sent what), it goes into **the
   user's own document storage**: Google Drive, OneDrive, Dropbox or another place the user has
   access to and the AI has a connection to. The simplest is a spreadsheet (Google Sheet / Excel).

## Building a new page

### 1. Ask, one question at a time

Look through the brain first and don't ask what is already there.

- **What decision or action does the page help with?** For example "who do I need to act on today",
  "who hasn't paid".
- **Who looks at the page?** Only the user, or others too (clients, team, participants)? If others,
  what **not** to show them (email, amounts, notes).
- **Which sources?** Check which connections (connectors) exist and say in plain words what each
  source gives. If a needed connection is missing, say how to add it.
- **What has to be remembered that the sources don't give every time?** If anything, where: which
  folder in the user's Drive (or elsewhere). If there is no such place, suggest a Drive folder and
  ask for permission.
- **How often to update?** By hand in a chat ("update the dashboard") or also automatically every day.

### 2. Write the page's skill into the brain

File `skills/<page-name>/SKILL.md`. It contains:

- **description:** when to use the skill (what the user says: "update …", "who is …").
- **Where things are:** the page address, where the data is kept (folder and file name), the page template.
- **Sources and what they mean.** For each source: where exactly to read and what it means. For
  example: "a payment in the bank whose reference has the invoice number → the invoice is paid";
  "a call titled Start → the person started that day". Also write what a source does **not** prove.
- **How to match:** how to recognise the same person or thing across sources (name, company,
  invoice number). If the sources and what the user says don't agree, show what the sources say and
  ask before writing.
- **Steps:** take the previous state → read the sources → correct the state → save the new state →
  build the page → publish it at the same address → short summary.
- **Limits:** what must not be done (for example sending emails, changing anything in the bank,
  deleting files).

Add the skill to the brain's `AGENTS.md` skills table (one row: name and when to use it), so every AI finds it.
Show the skill to the user before you build the page.

### 3. Build the page

- The page is one HTML file. **The data is inside the page** in one block
  `<script type="application/json" id="data">[ … ]</script>`, and the page draws itself from it.
  The page code itself doesn't keep or save data anywhere.
- The **template** (the same file with an empty data block `[]`) lives in the brain, for example
  `pages/<page-name>.html`. The finished page with real data **does not go into the brain** if it
  contains personal data.
- Publish the page and **always use the same address**. When you update, publish to the same
  address, not as a new link. Write the address into the page's skill.
- If others see the page, don't show them what they don't need to see. For example first names
  only by default, with a button for full names.

### 4. Check

Open the finished page and check that all rows are there and the numbers match the sources. Tell the
user what you checked and what you couldn't check.

## Keeping data in document storage

- **One table = one row per thing** (person, project, invoice), the first column a short id.
- If the AI's connection can change a file's content, update the same file. If it can't (for
  example the Google Drive connection can only create new files), make a **new file with the date**
  (`<name> YYYY-MM-DD`) in the same folder on every update. **The newest file is the current
  state.** Don't delete old ones without the user's permission.
- Personal data (email, payments) stays there and inside the page, not in a brain file or anywhere public.
- Because the data is in the user's own folder, another AI can do the same work: read the table and
  follow the same skill.

## Automatic updates

If the user wants a fresh state every day, set up a scheduled task whose text is short: "read and
follow the skill `skills/<page-name>/SKILL.md`". All instructions live in the skill, not in the
task's text, so a change is made in one place only. Tell the user which connections must be
available to the task, and that the first run will show whether they work.

## Don't

- Don't build the page before the skill is in the brain.
- Don't use the artifact database or any other storage on Claude's servers.
- Don't make up data. If a source doesn't say it clearly, leave the cell empty.
- Don't publish every update as a new link.
