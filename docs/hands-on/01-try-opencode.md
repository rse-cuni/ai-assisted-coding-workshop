# Hands-on 1 · Try opencode

You use every key command from the slides once, on a small made-up dataset of plant
heights. The goal is not the analysis itself: the goal is to know which command does what.

**You need:** the training materials cloned (see [Before you start](../index.md)).

**Time:** about 25 minutes.

??? note "Part 1: Start opencode in the right folder"

    opencode works in **one folder**, the project. It reads and changes files there,
    and it keeps your conversations per folder. Choose the folder before you start.

    Create the project folder and copy the data into it:

    ```bash
    mkdir ~/exercise_one
    cp ~/training-materials/AI-Assisted-Coding-Workshop/firstSteps/* ~/exercise_one/
    ```

    Turn the folder into a git repository. opencode's `/undo` uses git to take back
    file changes, so this gives you a safety net:

    ```bash
    cd ~/exercise_one
    git init
    git add .
    git commit -m "Starting point"
    ```

    Now [open opencode](../index.md#open-opencode) with the **opencode** tile, and set
    the last part of the project directory to `exercise_one`. `yourusername` stands
    for your own username:

    ```text
    Project directory: /home/yourusername/exercise_one
    ```

    Choose a model: type `/models` and pick the one the instructor named.

??? note "Part 2: Plan first, then build (++tab++)"

    opencode has two main modes, called *agents*:

    - **Plan** — the agent reads and thinks, but should not change your files.
    - **Build** — the agent can edit files and run commands.

    ++tab++ switches between them. The current mode is shown next to the input box.

    Switch to **Plan** and ask:

    > What is in this folder? What questions could we answer with plant_growth.csv?

    Read the answer. Then ask for a concrete plan:

    > I want a Python script that plots average height over time for each fertilizer
    > group, one line per group, and saves it as growth.png. How would you do it?
    > Don't write any code yet.

    If you like the plan, switch to **Build** with ++tab++ and tell it to go ahead:

    > Do it.

    When it finishes, **read the final summary**. Then open `growth.png` and look
    at it.

??? note "Part 3: Add context yourself: `@file` and `!command`"

    You don't have to wait for the agent to find things. You can give it context directly.

    **`@file`** adds a file to the conversation. Type `@` and start typing the name. A
    list appears; pick the file:

    > Look at @plant_growth.csv. Does anything in the data look wrong?

    !!! example "Check it yourself"
        This dataset has two problems planted in it. Did the agent find both? Look at
        plant `C3` on day 15, and plant `M2` on day 9. An agent may also explain a
        problem away as "natural variation" when it is really an error in the data.

    **`!command`** runs a shell command **yourself**, without the agent deciding
    anything. The output goes into the conversation, so the agent sees it too:

    ```text
    !ls -l
    ```

    ```text
    !python3 plot_growth.py
    ```

    (Use the script name your agent actually created.)

    Did a typo in the data change the plot? Ask the agent to fix the script, not the data:

    > The script should skip missing values and ignore heights above 100 cm. Print how
    > many rows it skipped.

??? note "Part 4: Stop the agent (++esc++)"

    Sometimes the agent goes the wrong way, or works on something much bigger than you
    wanted. Stop it early: that saves time and money.

    Ask for something big:

    > Write a detailed 20-page report about plant fertilizers, with references.

    While it is working, press ++esc++. (Some versions ask you to press it twice.)

    Then tell it what you want instead. You don't have to start again.

??? note "Part 5: Give the agent a memory: `/init` and AGENTS.md"

    `AGENTS.md` is a plain Markdown file in the project folder. opencode reads it at the
    start of **every** session: it holds the rules and a map of the project.

    Type:

    ```text
    /init
    ```

    The agent looks at the project and writes `AGENTS.md`. **Open it and read it.** It is often too long, or wrong in a few places. Fix it by hand, or ask
    the agent to fix it.

    Add a rule of your own at the end of the file, for example:

    ```markdown
    ## Rules
    - Never change plant_growth.csv. It is raw data.
    - Use only the Python standard library and matplotlib.
    ```

    Short and correct is better than long and out of date.

??? note "Part 6: Sessions: `/new`, `/sessions`, `/compact`"

    Everything in the current conversation is *context*. A long conversation that wanders
    is slower, more expensive and gives worse answers.

    **`/new`** starts a clean conversation. Use it when you start a new task:

    ```text
    /new
    ```

    Check that the new session knows your rules, even though you never told it in this
    conversation:

    > Remove the rows with problems from the CSV file.

    It should refuse, or ask you first, because of the rule in `AGENTS.md`.

    **`/sessions`** lists your earlier conversations. Open the one from Parts 2–4 and
    see that it is all still there.

    **`/compact`** replaces a long conversation with a summary of it. That frees context,
    but details can get lost. If something was important, ask the agent to save it to a
    file first:

    > Save a short summary of what we found about the data problems to NOTES.md.

    ```text
    /compact
    ```

??? note "Part 7: Save your work with git"

    The agent changed several files. See exactly what changed:

    ```bash
    git status
    git diff
    ```

    If you are happy with it, save a checkpoint:

    ```bash
    git add .
    git commit -m "Growth plot and AGENTS.md"
    ```

    If the agent broke something, `/undo` in opencode takes back its last change.
    `git` lets you go back to any commit.

## What you have now

- [ ] A model chosen with `/models`
- [ ] A plan made in **Plan** mode and built in **Build** mode
- [ ] Files and command output added with `@file` and `!command`
- [ ] An agent stopped with ++esc++
- [ ] An `AGENTS.md` you have read and fixed
- [ ] Used `/new`, `/sessions` and `/compact`
- [ ] Your changes saved in a git commit

## Common problems

??? warning "The agent changed the data file anyway"
    Restore it from git:

    ```bash
    git checkout -- plant_growth.csv
    ```

    Or copy it again from `~/training-materials/AI-Assisted-Coding-Workshop/firstSteps/`.

??? warning "`python3: No module named matplotlib`"
    Ask the agent to fix it. It will usually install the package. Read the command it
    runs before it runs it.
