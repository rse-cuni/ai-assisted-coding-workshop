# Hands-on 1 · Try opencode

**Use case:** you ran a small greenhouse experiment. Fifteen plants in three groups
(no fertilizer, compost, mineral fertilizer) were measured every three days for three
weeks. The heights are in `plant_growth.csv` (the data is made up). You want to know
which fertilizer works best, and you want a plot that shows it.

**Target:** the analysis is only an excuse. The goal is to use every key command from
the slides once, so you know which command does what. At the end, your project is on
GitHub with a clean history and a feature branch merged into `main`, and you
know how to go back to any earlier version.

**You need:** to know how to create a folder and open opencode (see [Before you start](../index.md)).

**Time:** about 45 minutes.

??? note "Part 1: Create the project folder and open opencode"

    opencode works in **one folder**, the project. It reads and changes files there,
    and it keeps your conversations per folder. Choose the folder before you start.

    [Create a folder](../index.md#one-folder-for-each-exercise) called `exercise_one`
    in your home folder.

    Then [open opencode](../index.md#open-opencode) with the **opencode** tile, and set
    the last part of the project directory to `exercise_one`. `yourusername` stands
    for your own username:

    ```text
    Project directory: /home/yourusername/exercise_one
    ```

    Type `/models` and pick **qwen3.8-27b** under **CUNI LiteLLM**.

??? note "Part 2: Let the agent set up the project"

    You don't type commands in a terminal today. You tell the agent what you want, and
    it runs the commands.

    opencode starts in **Build** mode, which can run commands. (More about modes in
    Part 3.)

    Get the training materials, and copy the files for this exercise into the project:

    > Clone https://github.com/rse-cuni/training-materials.git into my home folder, as
    > ~/training-materials. The repository is large: get only the latest version of
    > the AI-Assisted-Coding-Workshop folder (a shallow, sparse clone). Then copy the
    > files from ~/training-materials/AI-Assisted-Coding-Workshop/firstSteps/ into
    > this folder.

    The agent may ask for permission to work outside the project folder. Allow it.

    !!! tip "Why only one folder?"
        The full repository holds the materials of other courses too, about 160 MB. The
        one folder you need is under 2 MB and arrives in seconds. When a download is
        slow, say what you actually need: the agent knows the tricks.

    !!! question "Why copy instead of working in the cloned folder?"
        The agent reads everything in the folder it runs in. In a small folder with only
        the exercise files, it sees just the task, like in a real project. The original
        also stays clean, so you can copy it again if something goes wrong.

    Every saved checkpoint (a *commit*) records who made it. Tell git who you are. Use
    the email of your GitHub account if you have one:

    > Set my git name to "Your Name" and my email to "you@example.com", for all
    > repositories.

    Turn the folder into a git repository. opencode's `/undo` uses git to take back
    file changes, so this gives you a safety net:

    > Make this folder a git repository with the main branch called main, and commit
    > all files with the message "Starting point".

??? note "Part 3: Plan first, then build (++tab++)"

    opencode has two main modes, called *agents*:

    - **Plan** — the agent reads and thinks, but should not change your files.
    - **Build** — the agent can edit files and run commands.

    ++tab++ switches between them. The current mode is shown next to the input box.

    Switch to **Plan** and ask for a plan:

    > I want a Python script that plots average height over time for each fertilizer
    > group, one line per group, and saves it as growth.png.

    The agent looks at the folder by itself first. Read its plan. If you like it,
    switch to **Build** with ++tab++ and tell it to go ahead:

    > Do it.

    When it finishes, **read the final summary**. Then open `growth.png` and look
    at it.

    !!! example "Check it yourself"
        The data has two errors planted in it: plant `C3` on day 15, and plant `M2`
        on day 9. The agent's script probably handles them already. But did the
        summary **tell you**? Agents often make decisions like this quietly.

??? note "Part 4: Add context yourself: `@file` and `!command`"

    You don't have to wait for the agent to find things. You can give it context directly.

    **`@file`** adds a file to the conversation. Type `@` and start typing the name. A
    list appears; pick the file. Use the script name your agent actually created:

    > Look at @plant_growth.csv and @plot_growth.py. Did the script skip or change
    > any rows? Which ones, and why?

    Look at the data with your own eyes too: open `plant_growth.csv` in the file
    browser and find plant `C3` on day 15.

    **`!command`** runs a shell command **yourself**, without the agent deciding
    anything. The output goes into the conversation, so the agent sees it too.
    Run the script yourself:

    ```text
    !python3 plot_growth.py
    ```

??? note "Part 5: Stop the agent (++esc++)"

    Sometimes the agent goes the wrong way, or works on something much bigger than you
    wanted. Stop it early.

    Ask for something big:

    > Write a detailed 20-page report about plant fertilizers, with references.

    While it is working, press ++esc++. (Some versions ask you to press it twice.)

    Then tell it what you want instead. You don't have to start again.

??? note "Part 6: Give the agent a memory: `/init` and AGENTS.md"

    `AGENTS.md` is a plain Markdown file in the project folder. opencode reads it at the
    start of **every** session: it holds the rules and a map of the project.

    Type:

    ```text
    /init
    ```

    The agent looks at the project and writes `AGENTS.md`. **Open it and read it.** It is often too long, or wrong in a few places. Fix it by hand, or ask
    the agent to fix it.

    Add some rules of your own at the end of the file. Copy these:

    ```markdown
    ## Rules
    - Never change plant_growth.csv. It is raw data.
    - Use only the Python standard library and matplotlib.

    ## Style of output
    - Be concise, speak in plain terms
    - Use a lot of emojis
    ```

    The emojis are only there so you can clearly see the file working. Remove them
    afterwards if you like.

    Short and correct is better than long and out of date.

??? note "Part 7: Sessions: `/new`, `/sessions`, `/compact`"

    Everything in the current conversation is *context*. A long conversation that wanders
    is slower, more expensive and gives worse answers.

    **`/new`** starts a clean conversation. Use it when you start a new task:

    ```text
    /new
    ```

    Check that the new session knows your rules, even though you never told it in this
    conversation:

    > Remove the rows with problems from the CSV file.

    It should refuse, or ask you first, because of the rule in `AGENTS.md`. The answer
    should also be short and full of emojis. You never asked for that in this
    conversation: it comes from `AGENTS.md`.

    **`/sessions`** lists your earlier conversations. Open the one from Parts 3–5 and
    see that it is all still there.

    **`/compact`** replaces a long conversation with a summary of it. That frees context,
    but details can get lost. If something was important, ask the agent to save it to a
    file first:

    > Save a short summary of what we found about the data problems to NOTES.md.

    ```text
    /compact
    ```

??? note "Part 8: Save your work with git"

    Ask the agent what changed, and read its answer:

    > Show me what changed since the last commit.

    > Make two commits: one with the plot script and growth.png, and one with
    > AGENTS.md and NOTES.md. Use short, clear messages.

    > Show me the list of commits.

    Now try the safety net. Ask the agent to break something:

    > Delete @growth.png and commit this change.

    Look in the file browser: `growth.png` is gone. Now type:

    ```text
    /undo
    ```

    Look again: `growth.png` is back. `/undo` takes back the agent's last change to your
    files.

    The commit that deleted the file is still in git's history, though. `/undo`
    brings back files, not commits. Check it and fix it:

    > Show me what changed since the last commit. Then commit growth.png again.

??? note "Part 9: Put it on GitHub"

    You need a GitHub account. If you don't have one, create it at
    [github.com/signup](https://github.com/signup).

    **1. Create an empty repository.** Open [github.com/new](https://github.com/new):

    - Repository name: `plant-growth`
    - Choose **Private**.
    - Don't add a README, `.gitignore` or license: the repository must be empty.

    Click **Create repository**.

    **2. Create an access token for this repository.** A token is a password for
    programs. This one opens only one repository, and only for a few days. Open
    [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new):

    - Token name: `workshop`
    - Expiration: **7 days**
    - Repository access: **Only select repositories**, and pick `plant-growth`
    - Permissions: add **Contents** and set it to **Read and write**

    Click **Generate token** and copy it. GitHub shows it only once.

    **3. Save the token in a file in JupyterHub.** Create the file yourself in
    JupyterHub, not through the agent. In JupyterHub's file browser on the left, go to
    your home folder. Right-click an empty space, choose **New File**, and name it
    `github_token.txt`. Open it, paste the token, and save it with ++ctrl+s++.

    !!! danger "Keep the token out of the chat"
        Everything you type in the chat goes to the model and stays in the session
        history. The agent only needs to know where the file is. The file is outside
        the project folder, so it never ends up in a commit.

    **4. Let the agent push.** Go back to your new repository on GitHub. Its page
    shows the HTTPS address, for example `https://github.com/yourname/plant-growth.git`.
    Copy it and use it in place of the address below:

    > Connect this folder to my GitHub repository
    > https://github.com/yourname/plant-growth.git and push it. My access token is in
    > ~/github_token.txt: set up git to read it from that file when pushing. Never
    > print the token, and don't copy it into any file.

    The agent may ask for permission to read a file outside the project folder.
    Allow it.

    !!! tip "The push fails?"
        *403* or *Permission denied* usually means the token is wrong: check that it
        has access to `plant-growth`, with **Contents: Read and write**. If you made a
        mistake, create a new token and paste it into `github_token.txt` instead of
        the old one.

    Open your repository on GitHub. The instructor shows you around; look at:

    - **Files**: the same files as in your folder.
    - **Commits**: click the number of commits. Every commit from Part 8 is there,
      with its message. Click one: green lines were added, red lines were removed.
    - **Settings**: who can see the repository (*Danger Zone* → change visibility),
      and who can change it (*Collaborators*).

??? note "Part 10: Go back to an earlier version"

    Every commit is a saved version of the whole project, and you can go back to any
    of them. Find an early one on GitHub:

    1. Open your repository and click the number of commits.
    2. Find the commit **Starting point**, the very first one.
    3. Click the copy button next to it to copy its *commit id* (a code like
       `3f2a9c1`).

    Ask the agent to take you there. Use your own commit id:

    > Let me look at the project in this folder as it was at commit 3f2a9c1. Don't
    > change any branch, and don't delete any commits.

    The agent may mention a *detached HEAD*. That only means you are looking at an
    old version instead of the newest one. You don't need to know more.

    Look in the file browser: the plot script, `growth.png` and `AGENTS.md` are gone.
    The folder is back at the start of the exercise. Nothing is lost, it is only
    hidden. Come back to the newest version:

    > Go back to the latest version on the main branch.

    Look again: everything is back.

    !!! warning "Watch for `reset --hard` and `push --force`"
        If the agent wants to use `git reset --hard` or `git push --force`, stop it
        with ++esc++. These throw away commits, also the ones already on GitHub.

??? note "Part 11: Try an idea on a feature branch"

    A **branch** is a separate line of commits. You try an idea there, and `main`
    stays untouched until you decide.

    > Create a branch called error-bars. On it, add error bars (standard deviation)
    > to the plot, run the script to make a new growth.png, and commit and push the
    > branch.

    GitHub may offer *Compare & pull request*, and the agent may suggest it too. A
    pull request is how teams review a change before it goes into `main`. Not
    today: skip it.

    Compare the two branches on GitHub. Open the branch menu (it says `main`), and
    open `growth.png` on each branch: on `error-bars` the plot has error bars, on
    `main` it has not.

    You like the idea. Bring it into `main`:

    > Merge the error-bars branch into main, and push main.

    Open `growth.png` on `main` on GitHub: the error bars are there now.

## What you have now

- [ ] A model chosen with `/models`
- [ ] The project set up by the agent: materials cloned and copied, git started
- [ ] A plan made in **Plan** mode and built in **Build** mode
- [ ] Files and command output added with `@file` and `!command`
- [ ] An agent stopped with ++esc++
- [ ] An `AGENTS.md` you have read and fixed
- [ ] Used `/new`, `/sessions` and `/compact`
- [ ] A deleted file brought back with `/undo`
- [ ] Commits made by the agent, pushed to GitHub
- [ ] An earlier version opened by its commit id, then back to the latest
- [ ] A feature branch on GitHub, compared with `main` and merged into it
