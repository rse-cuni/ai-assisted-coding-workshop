# Hands-on 2 · Explore the problem

You start your own small project. Don't ask the agent for code first. **Talk about the
problem first**: what you will build, with which tools, and what is still unclear. Then
build in small steps, test each step yourself, and save each working step with git.

**Time:** the rest of the workshop, in rounds.

??? note "Part 1: Pick a project"

    Pick something small that **you** would use, and that you can test yourself in a
    minute. A project of your own is best. If you have no idea, take one of these:

    - **Free time finder:** upload two timetables (`.ics` files) and see the times when
      both people are free.
    - **Your data, one plot:** a script that reads a CSV file from your work and makes
      the plot you always make by hand.
    - **A small browser game:** one HTML file, for example a reaction-time test or snake.
    - **A tool for a task you repeat:** rename files, convert a format, check a reference list.

    !!! warning "Sensitive data"
        Don't give the agent confidential or personal data, or unpublished results,
        unless you know where the model runs and what its terms are. For practice, use a
        small sample or made-up data.

    Make an empty project folder for it and start git:

    ```bash
    mkdir ~/exercise_two
    cd ~/exercise_two
    git init
    ```

    [Open opencode](../index.md#open-opencode) with the **opencode** tile, and set the
    last part of the project directory to `exercise_two`. `yourusername` stands for
    your own username:

    ```text
    Project directory: /home/yourusername/exercise_two
    ```

??? note "Part 2: Talk before you build"

    Describe the idea in plain words, then let the agent ask questions and suggest
    options. A good first prompt:

    > I want to build: *(your idea, two or three sentences: who uses it and what for)*.
    > Don't write any code yet. First ask me questions about everything that is unclear.
    > Then suggest two or three ways to build it, with the technologies, and the pros
    > and cons of each.

    Answer its questions. Push back when something sounds too big:

    > What is the simplest version that would still be useful to me?

    !!! tip "Write in English"
        Models are trained mostly on English text and usually work best in English.
        Other languages work too.

??? note "Part 3: Write down what you agreed"

    Before you build, save the result of the discussion in a file. A new session can
    then start from the file instead of from a long conversation:

    > Write what we agreed into PLAN.md: the goal, the chosen approach, and a list of
    > small steps. Each step must be something I can test myself.

    Read `PLAN.md` and correct it. Then run `/init` to create `AGENTS.md`, and commit both:

    ```bash
    git add .
    git commit -m "Plan"
    ```

??? note "Part 4: One small step, then test it"

    Work in a loop:

    1. **Small task:** ask for **one** step from `PLAN.md`.
    2. **The agent works.** Read its final summary.
    3. **You test it**, like a user would:
        - web app: click through everything
        - game: play it
        - script: run it on a small sample and compare with a result you worked out by hand
        - data and plots: check a few values by hand, and look at the plot
    4. **Works?** Commit it. **Doesn't work?** Tell the agent what is wrong.

    ```bash
    git add .
    git commit -m "Step 1: ..."
    ```

    !!! warning "\"Done, everything works\""
        Agents often say this when it isn't true. Your test is what counts, not the
        agent's summary.

??? note "Part 5: Tell the agent what is wrong"

    A precise bug report saves loop rounds, and that saves time and money. Say:

    - what you did,
    - what you expected,
    - what happened instead.

    Add the error message, or a screenshot (paste it into the chat). For example:

    > I uploaded both .ics files and clicked "Find free time". I expected a list of
    > slots, but the page stays empty. The browser console says:
    > `TypeError: event.start is undefined`

    If the agent goes round in circles on the same bug, stop it (++esc++) and step back:

    > We have tried this three times. Is this approach wrong? Suggest a different one.

    Agents rarely suggest a change of direction on their own. You have to ask.

??? note "Part 6: Put it on GitHub"

    Before the first push, make sure no secrets go in. Create `.gitignore`:

    ```text
    .env
    *.key
    __pycache__/
    ```

    !!! danger "Never commit an API key"
        An API key is a password that someone pays for. On GitHub the **whole history**
        is public: a file you delete later still stays in old commits.

    **Log in to GitHub** from the terminal. You do this only once:

    ```bash
    gh auth login
    ```

    Answer the questions like this:

    - Where do you use GitHub? **GitHub.com**
    - Preferred protocol for Git operations? **HTTPS**
    - Authenticate Git with your GitHub credentials? **Yes**
    - How would you like to authenticate? **Login with a web browser**

    `gh` prints a one-time code. Open
    [github.com/login/device](https://github.com/login/device) in your browser, sign
    in, and enter the code. The terminal then says `Logged in as ...`.

    **Create the repository and push** in one step. Run this in your project folder:

    ```bash
    cd ~/exercise_two
    gh repo create my-project --public --source=. --push
    ```

    This creates `my-project` on your GitHub account, connects it to your folder and
    uploads your commits. Open the address it prints: your code and its history are there.

    Next time, after a new commit, `git push` is enough.

    !!! tip "Log out after the workshop"
        Your GitHub login stays saved in your home folder. When you no longer need it here:

        ```bash
        gh auth logout
        ```

## What you have now

- [ ] A project idea, discussed with the agent before any code
- [ ] `PLAN.md` with small steps you can test
- [ ] `AGENTS.md` you have read
- [ ] At least one step built, tested by you, and committed
- [ ] A `.gitignore` and your project pushed to GitHub

## Common problems

??? warning "The conversation is long and the agent gets worse"
    Ask it to update `PLAN.md` with what is done and what comes next, then start a
    clean session with `/new`:

    > Read PLAN.md and continue with the next step.

??? warning "The agent changed things I didn't ask for"
    Look at `git diff`. Take back the last change with `/undo`, or throw away all
    changes since the last commit:

    ```bash
    git restore .
    ```

??? warning "`git push` asks for a username and password"
    Git doesn't know your GitHub login yet. Run `gh auth login` again and answer **Yes**
    to "Authenticate Git with your GitHub credentials?".

??? warning "`gh repo create` says the name already exists"
    You already have a repository with that name on GitHub. Pick another name, for
    example `gh repo create my-project-2 --public --source=. --push`.
