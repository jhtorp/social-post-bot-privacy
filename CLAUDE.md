# social-post-bot-privacy — Social Post Bot privacy page (Torp Media project)

This repo is part of the `social-post-bot` project in Torp Media's business OS.
The TM-agency `CLAUDE.md` in the workspace root applies automatically —
operations layer only.

- **Session start:** read `../../internal/social-post-bot/status.md` and
  `needs.md` in the state folder — they are the source of truth, not local
  TODO files.
- **What this is:** a single static page (`index.html`) served via GitHub
  Pages, used as the Privacy Policy URL + Data Deletion Instructions URL for
  the Meta app. Keep it truthful to what the bot actually does.
- **Session end:** when the owner says "wrap up" (or the work clearly
  concludes — offer it), follow the `session-wrap-up.md` playbook in
  `playbooks/` at the workspace root.
- **Nested repo:** run `git rev-parse --show-toplevel` before git operations;
  commits belong to this repo, never the parent.

This file is committed to the project repo (which is pushed publicly) —
keep it free of anything sensitive; relative paths only.
