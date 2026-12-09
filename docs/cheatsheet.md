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
| `/goal` | Give the agent a goal to keep working towards over many rounds |
| `/undo` | Take back the agent's last change (the folder must be a git repository) |

## Git

| Command | What it does |
|---|---|
| `git init` | Turn the current folder into a repository |
| `git status` | What has changed since the last commit |
| `git diff` | Exactly what has changed, line by line |
| `git add .` then `git commit -m "..."` | Save a checkpoint |
| `git restore .` | Throw away all changes since the last commit |
| `git log --oneline` | List of checkpoints |
| `git push` / `git pull` | Upload to / download from GitHub |
| `git clone URL` | Download a whole repository the first time |

Put secrets in `.env` and list `.env` in `.gitignore`. **Never commit an API key.**

## Prompts that help

> Don't write any code yet. First ask me questions about everything that is unclear.

> What is the simplest version that would still be useful to me?

> Save a short summary of what we discussed to NOTES.md.

> We have tried this three times. Is this approach wrong? Suggest a different one.

> You are done when `...` passes / prints `...`.

> Double-check your work. What could be wrong?
