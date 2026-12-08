@AGENTS.md

# Claude workflow

## Vault and docs
- The project's notes, roadmap and guides live outside this repo; your global instructions say where to find them.
- New docs go in the vault, not the repo: the repo keeps only README.md, CLAUDE.md, AGENTS.md and `.claude/skills/`.
- Leave the sections marked `<!-- auto -->` alone, because the sync agent rewrites them.
- Skills: `build-and-test` (troubleshooting, reading results), `supabase-migration` (schema changes), `nocturne-ui` (design system and prototype source).

## Git & attribution
- Commits are authored **only** as `dariangermann <290981132+germanndarian@users.noreply.github.com>` (GitHub: `germanndarian`).
  Commit with `git -c user.name="dariangermann" -c user.email="290981132+germanndarian@users.noreply.github.com" commit …`.
- **No** `Co-Authored-By: Claude …` trailers and **no** "Generated with Claude Code" lines in commits or PR descriptions.
- Never use or reference the `ia24germannd` GitHub account.
- `main` is protected: work on a branch (`feature/…`, `chore/…`, `fix/…`), open a PR, and the **Build & test** CI check must pass.
  No direct pushes, no force pushes. Merge with squash.
- PR descriptions are **short**: up to three bullets of what changed, in plain words, and one **Checked:** line (the tests and build that ran,
  anything looked at by hand). Add **For you:** only when the maintainer has to do something, and **Open:** only when something is unfinished
  or not checked, one line each. Nothing else: no why, no how it works, no step-by-step test plan.

## Secrets
- Supabase URL and anon/publishable key live in `Config/Secrets.xcconfig` (gitignored). Never commit keys.
- Never put the `service_role` / secret key in the app.
