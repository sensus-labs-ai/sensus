# Sensus

Sensus keeps your preferences for how agents should work. When you correct an agent or state a lasting preference, it is saved, and from then on every agent you use gets it. You see, change, turn off and undo every preference in the web app at https://intel.sensuslabs.ai.

This is the Sensus plugin for Claude Code and Codex. It needs Node 20 or later and a Sensus account, which is free for the first 14 days.

## Install

Claude Code:

```
claude plugin marketplace add sensus-labs-ai/sensus
claude plugin install sensus-intel@sensus-labs
```

Codex:

```
codex plugin marketplace add sensus-labs-ai/sensus
codex plugin add sensus-intel@sensus-labs
```

In Codex, run `/hooks` once in a session and trust the Sensus hook. Codex does not run a plugin's hook until you have.

Then start a new session in the folder you work in and say:

```
onboard this onto sensus
```

A page opens in your browser. Sign in, check that it shows the code your agent tells you, and press approve. That connects this computer once, for Claude Code and Codex and every folder. Your agent then says which Sensus account the computer was connected to. Only approve a computer you asked your own agent to connect.

## What it does

- At the start of every session it loads your preferences for everywhere and the list of your scopes, so the agent has them before your first message. A scope is who or what your work is for, with a few lines saying what it covers. It waits a few seconds at most and never holds a session up.
- It tells the agent which git repository the session is in. When what one of your scopes covers names that repository, the agent reads that scope before it starts.
- It gives the agent the Sensus tools: read preferences, save a correction, change one, turn one off, remove one, and make, change or remove a scope or an activity. The agent acts as you and can do what you can do in the web app, and nothing more. It asks you in the chat before it removes anything.
- The `onboard` skill puts the work in a folder on Sensus: it finds or makes the scope for it, reads the folder's docs, and saves what it finds as preferences.

## Everything it runs, reads and sends

The plugin is one program, `dist/sensus.mjs`, built from source and not minified so it can be read. It has no dependencies and installs nothing. It is started three ways: by the session-start hook and, in Claude Code, after each file the agent reads or changes (`hooks/hooks.json`), and as a local MCP server for the length of a session (`.mcp.json`).

It runs these programs, each with a fixed list of arguments and never through a shell:

- `git remote get-url origin` (and `git remote`), in the folder the session is in, to learn which repository it is. When that folder is not a repository, the same in each folder just inside it. After a file is read or changed, the same in that file's folder.
- The system's key store, to keep and read its own key: `/usr/bin/security` on macOS, `secret-tool` on Linux.
- `/usr/sbin/scutil --get ComputerName` on macOS, to name the computer on the approve page.
- `open`, `xdg-open` or `rundll32 url.dll,FileProtocolHandler`, once, to open the approve page in your browser when you connect.

It keeps one more file per session in the system's temporary folder: the addresses of the repositories that session was already told about, so it says each one once. It holds nothing else.

It reads and writes one secret on your computer: its own key, which Sensus issues to this computer when you approve it in the browser. The key is kept in the system's key store where there is one (the Keychain on macOS, the secret service on a Linux desktop) and otherwise in `~/.sensus/credentials.json`, readable only by you. It reads no other credential, no environment secret and no file of yours. The agent never sees the key.

It talks to one server, https://intel.sensuslabs.ai, over HTTPS, and sends:

- your computer's name, once, when you connect it;
- the tool calls your agent makes, such as a preference it saves, with the key.

The address of the repository you are in is read on your computer, cut down to host/owner/name, and put in the session's own text for your agent. The plugin does not send it to Sensus. Your agent may write it into what a scope covers when it makes a scope for that work, as the `onboard` skill does, and you can read and change that text in the web app.

It does not read your chats, your code or your files, and it does not change Claude's or Codex's settings. To cut a computer off, open "account" in the web app and press "disconnect". A computer that nothing has used for 90 days is disconnected by itself, and connects again with one approval.

Three environment variables change where it looks, for development: `SENSUS_ORIGIN` (another Sensus address; a key is only ever sent over HTTPS or to localhost), `SENSUS_HOME` (the folder for the key file) and `SENSUS_STORE=file` (use the file only).

## Licence

The plugin is under the MIT licence (`LICENSE`). The name Sensus and the "s." mark are Sensus Labs' and are not part of that licence.
