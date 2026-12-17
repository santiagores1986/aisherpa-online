---
name: its-broken
description: "Find out what isn't working in their AI system in the Claude app and fix it, in plain words: the project, the plugin, the Google connectors, their AIOS folder in Drive. USE WHEN it's broken, something broke, this isn't working, the commands disappeared, Claude forgot me, a connector stopped, error, help it stopped working."
---

# it's broken

They're not an engineer. Find what broke, explain it plainly, and fix what's safe.

1. First of all, before any other check: if you are not inside one of their projects (you don't
   have its Instructions), say so in the first line of your answer: they're in a chat outside their
   project; open Projects (left sidebar) and pick it. Then ask one thing: "What did you notice, and
   when did it last work?" Skip it if they already said.
2. Check, and note each result:
   - **Where are we?** Are you inside one of their projects (you have its Instructions)? If not, they
     typed in a chat outside a project: open Projects (left sidebar) and pick the project.
   - **Plugin:** can you see the AI Sherpa commands (`/aios-online:start`, `/aios-online:remember`...)?
     If not: Plugins (left sidebar; if it isn't there, inside Explore) → check that **Aios online**
     is listed under Your plugins. If it isn't: in Plugins, search `aios` → Aios online → Add. If it
     doesn't show up, the marketplace is missing too: Add → Add marketplace → Add from a repository →
     `santiagores1986/aisherpa-online` → Sync, then open Aios online → Add. No GitHub
     account is needed; if a GitHub page opens, close it.
   - **Google Drive:** can you search their Drive? **Google Docs:** can you read a Doc? A missing one:
     Plugins → Connectors → Google Drive or Google Docs → Connect, accept Google's screen. A new
     connection only reaches new threads: start a new one.
   - **Their AIOS folder:** does My Drive → AIOS exist with `start-here`, `about-me` and `priorities`
     inside? If it's missing or moved, find it (search by title) and tell them where it is; never
     recreate files that might exist elsewhere. If a starter Doc is missing from their whole Drive, or
     is only in the Trash, you fix it yourself: the Google Drive connector can't take files out of the
     Trash, so offer a fresh copy from the shared starter folder, as in step 0 of `start` (if the
     trashed copy holds their edits, use that copy's text instead), with the Google Drive connector,
     never by opening the browser. A copy never overwrites anything, so, as in `start`, you don't need
     their yes: do it and tell them in one line what you put back and from where. Ask first only when
     two versions differ (the trashed copy has edits the starter doesn't): offer A their edited text,
     B the clean starter, and wait. The Google Drive connector can read a trashed file: open it by its
     id (read its content) and compare; never assume you can't. Compare every time, even if the same
     Doc went missing before. If that read really fails, say so,
     put the clean starter back, and tell them their edits are still in the trashed copy. Don't send them to the Trash or to Drive's Activity panel; mention
     the Trash only if they ask.
   - **Out of date?** Our commands get better over time, and updates don't always arrive on their own:
     Plugins → Add → Manage marketplaces → the ⋮ on the aisherpa-online card → Check for updates.
   - **Anthropic:** check status.anthropic.com for an outage.
3. Explain in three short parts: what broke, why (say when you're guessing), what still works.
4. Walk them through the fix step by step, one step at a time. Anything you can't fix: write a short
   message they can send to Santiago at AI Sherpa (santiago@aisherpa.me), ready to copy, with what
   broke, when, and what each check showed.
Never tell them to delete a project, a connector or their files to reset anything.
