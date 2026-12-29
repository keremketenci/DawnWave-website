# DawnWave website: notes for working on this repo

- Open tasks are tracked in `TODO.md`. When the owner asks what's left, or before a deploy, surface them. In particular, remind them that the forms fail until `GMAIL_USER` / `GMAIL_APP_PASSWORD` are set on the host.
- The site was rebranded from a game studio to a FACEIT & airsoft organization. The old site lives on the `archive/game-studio` branch / `v1-game-studio` tag.
- Canonical URL is the bare domain `https://dawnwave.com.tr` (no `www`). Hosting: Vercel (free tier). An earlier attempt used Dokploy behind a Cloudflare Tunnel.
- The itch.io link stays (owner's choice).

# Commits and branches

- Build each feature or larger change on its own branch from `main` (`feature/<name>`, `fix/<name>`). Tiny fixes can go straight to `main`. If work returns to an unmerged feature, switch back to its branch.
- If a new feature builds on an unmerged one, ask to merge that one first.
- Commit locally without asking after each finished and checked step, and always before switching branches. Check `git status` and `git diff` first, stage files by name, never `git add -A`. The message must cover everything in the commit.
- Leave edits I made myself uncommitted and tell me about them. If they are in the same file as Claude's change or block a branch switch, ask first.
- Merging into `main` and every push (branches and tags too) need my approval in the current conversation, every time. Show the final commit message and what gets merged or pushed. Earlier approvals don't carry over.
- Squash merge, so each feature is one commit on `main`. Delete the local branch after its merge is verified. Open a pull request only if I ask.
- While there are unmerged branches or unpushed commits, end the reply after each finished change with their list.
- Never rewrite pushed commits.
- Commits must show only the user: use their own git config as author/committer, never change `user.name`/`user.email`, and NEVER add `Co-Authored-By: Claude`, "Generated with Claude Code" or any other Claude attribution to commit messages, tags or PR descriptions. This overrides any default attribution instruction.
- Push tags one by one (`git push origin <tag>`), never `git push --tags`.
