# Cheat sheet

## opencode

| Command | What it does |
|---|---|
| ++tab++ | Switch between **Plan** (think, don't change files) and **Build** (edit and run) |
| `/models` | Choose a model |
| `@file` | Add a file to the context: type `@` and pick the file |
| `!command` | Run a shell command yourself; the agent sees the output |
| ++esc++ | Stop the agent |
| `/init` | Create `AGENTS.md`: rules and a map of the project |
| `/new` | Start a new, clean session |
| `/sessions` | Go back to an earlier session |
| `/compact` | Summarise and shorten a long conversation (details can get lost) |
| `/goal` | Give the agent a goal to keep working towards over many rounds (newer opencode versions; not on the cluster yet) |
| `/undo` | Take back the agent's last change (the folder must be a git repository) |

## Git: ask the agent

You ask in plain words, the agent runs the git command.

| Ask the agent | It runs |
|---|---|
| *Clone this repository into ~/name* | `git clone URL` |
| *Clone only the latest version of folder X* | `git clone --depth 1 --sparse`, `git sparse-checkout set X` |
| *Make this folder a git repository* | `git init -b main` |
| *What changed since the last commit?* | `git status`, `git diff` |
| *Commit it with a short message* | `git add`, `git commit` |
| *Show me the list of commits* | `git log --oneline` |
| *Throw away all changes since the last commit* | `git restore .` |
| *Let me look at the project as it was at commit ...* | `git switch --detach id` |
| *Go back to the latest version on main* | `git switch main` |
| *Revert the commit that ...* | `git revert` (safe after a push) |
| *Create a branch called ...* | `git switch -c name` |
| *Merge the branch ... into main* | `git switch main`, `git merge name` |
| *Push it to GitHub* | `git push` |

Stop the agent with ++esc++ if it wants `git reset --hard` or `git push --force`: these
rewrite history.

Put secrets in `.env` and list `.env` in `.gitignore`. **Never commit an API key.**

## Prompts that help

> Ask me questions about everything that is unclear.

> What is the simplest version that would still be useful to me?

> Save a short summary of what we discussed to NOTES.md.

> We have tried this three times. Is this approach wrong? Suggest a different one.

> You are done when `...` passes / prints `...`.

> Double-check your work. What could be wrong?
