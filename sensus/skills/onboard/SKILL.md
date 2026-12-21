---
name: onboard
description: Put the work in this folder on Sensus - connect this computer, find or make the scope for the work, and save the preferences found here. Use when the person asks to onboard, set up, add or use Sensus here ("onboard this onto sensus", "can we use sensus here?").
---

Set the work in this folder up on Sensus for the person. Do every step yourself; only the approval in the browser needs them. Keep your messages to them short.

1. Connect. Call `sensus_connect`.
   - Already connected, or connected: go on.
   - Waiting: tell the person in one line that a page is open in their browser, to sign in if asked, to check that it shows the code from the answer, and to press approve. Then call `sensus_connect` again.
   - Denied, or an error: say so in one line and stop.

2. Find the scope. A scope is who or what the person's work is for, with a few lines saying what it covers. Call `sensus_preferences` with no arguments for the person's scopes, and run `git remote get-url origin`.
   - A scope's text names this repository, or is clearly this work: use it. Read it with `sensus_preferences` and `scope`, go on to step 3 and skip what it already has.
   - None fits: make one with `sensus_save_scope`. `name` is the repository's name in lowercase, or the folder's name when it is not a repository. `covers` says, in up to 100 words, what the work is and what the person does on it, from the README and what they told you; for a repository, end it with "work in the repository host/owner/name." using the address without `https://`, a user name or `.git` (`github.com/acme/shop`), so a session in this folder reads the scope by itself. The person asked to onboard, so do not ask again.

3. Learn how work is done here. Read what the folder says:
   - CLAUDE.md, AGENTS.md and other agent instruction files at any level, the README files, and `docs/` (contributing, architecture, conventions, decisions).
   - The package manager and scripts, and the lint, format, type-check and test setup.
   - The last 30 commit subjects (`git log --oneline -30`), for how commit messages are written.
   - What you already know about how this person works, from their global instructions and memory.

   Turn what you find into preferences. Each is one thing an agent can follow: a short lowercase name, `what` in one or two plain sentences, and `when` if it applies only some of the time. Keep only what would change what an agent does. Leave out generic advice and anything a linter already enforces. Never save a secret, a key, an internal address with a password in it, or personal details about other people.
   - How this work is done: `scope` set to the scope from step 2.
   - How this person works everywhere: no `scope`.

   Skip anything the answers in step 2 already list, and do not save two that say nearly the same. Save each with `sensus_save_preference`. If the person narrowed the request ("just the commit conventions"), save only those.

4. Wrap up. Tell the person, briefly:
   - the scope, and whether you made it or it was already there;
   - what you added to their intelligence, the scope's first and then the ones for everywhere, one line per name;
   - anything skipped or refused, in one line;
   - the scope's link from the tool answers, and that they can change, turn off or remove any preference there, or tell you what to change.

Onboarding never edits the folder. From the next session here, the person's preferences and scopes arrive at the start by themselves, and the agent reads this scope before it starts. When you talk to the person about them, call them their intelligence.
