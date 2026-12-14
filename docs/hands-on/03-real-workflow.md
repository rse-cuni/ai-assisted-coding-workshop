# Hands-on 3 · The real workflow

**Use case:** you build something small: your own idea, or a reaction-time game that
runs in the browser.

**Target:** work the way you would on a real project. Talk about the problem first,
then get a first version working, test it, add one small thing, test again, and keep
going. This is an open exercise: go as far as you like, and ask questions any time.

**Time:** the rest of the workshop. It is fine if you don't finish.

??? note "Part 1: Pick something and set up"

    Pick something small that **you** would use, and that you can test yourself in a
    minute. A project of your own is best.

    !!! example "No idea? Build a reaction-time game"
        A web page that waits a random time and then turns green. You click as fast as
        you can, and it shows your reaction time in milliseconds.

    !!! warning "Sensitive data"
        Don't give the agent confidential or personal data, or unpublished results,
        unless you know where the model runs and what its terms are. For practice, use a
        small sample or made-up data.

    [Create a folder](../index.md#one-folder-for-each-exercise) called `exercise_three`
    in your home folder.

    [Open opencode](../index.md#open-opencode) with the **opencode** tile, and set the
    last part of the project directory to `exercise_three`. `yourusername` stands for
    your own username:

    ```text
    Project directory: /home/yourusername/exercise_three
    ```

    Start git:

    > Make this folder a git repository with the main branch called main.

??? note "Part 2: Talk before you build"

    Describe the idea in plain words, then let the agent ask questions and suggest
    options. A good first prompt:

    > I want to build: *(your idea, two or three sentences: who uses it and what for)*.
    > First ask me questions about everything that is unclear.
    > Then suggest two or three versions: how each would look and work, and the pros
    > and cons of each.

    For the game, your idea could be: *a reaction-time game in the browser, just for
    fun. The page turns green after a random time, I click, and it shows my time.*

    Answer its questions. Then pick the version you like, or mix them: *"The second
    one, but with the colours of the first."*

    !!! tip "Write in English"
        Models are trained mostly on English text and usually work best in English.
        Other languages work too.

??? note "Part 3: The first version, and how to see it"

    When you have picked a version, the agent starts building it.

    When it is done, you want to try it. A web page or app has to open in your
    browser, but you work on a remote computer. Ask the agent:

    > How do I test this app, and can I view it? I am on my laptop, working on a
    > cluster node through JupyterHub.

    The agent usually starts a small web server and gives you a link. Open it. After
    each change, reload the page: you don't need a new link.

    The link works only for you, while you are logged in. Your neighbour can't open it.

    If your project is a script or a plot, you don't need this: run the script with
    `!command`, and open the result in the file browser.

??? note "Part 4: Test, add one small thing, test again"

    Now work in a loop:

    1. **Test it** like a user would:
        - web app: click through everything
        - game: play it
        - script: run it on a small sample and compare with a result you worked out by hand
        - data and plots: check a few values by hand, and look at the plot
    2. **Works?** Commit it:

        > It works. Commit it with a short message.

    3. **Add one small thing** you want, and go back to 1.

    For the game, small things could be: a *"Too early!"* message when you click before
    green, the best of five tries, a list of your best times, a nicer look.

    !!! tip "When something doesn't work"
        Tell the agent what you did, what you expected, and what happened instead. Add
        the error message, or a screenshot (paste it into the chat). For example:

        > I clicked before the page turned green. I expected a "Too early!" message,
        > but it showed a time of 0 ms.

??? note "Optional: Put it on GitHub"

    Before the first push, make sure no secrets go in:

    > Create a .gitignore that ignores .env, *.key and __pycache__/, and commit it.

    !!! danger "Never commit an API key"
        An API key is a password that someone pays for. On GitHub the **whole history**
        is public: a file you delete later still stays in old commits.

    Then do the same as in [Hands-on 1, Part 9](01-try-opencode.md): create an empty
    repository, and a new token for it. In JupyterHub's file browser, save the token
    in a new file in your home folder, for example `github_token_project.txt`. Then:

    > Connect this folder to my GitHub repository *(its address)* and push it. My
    > access token is in ~/github_token_project.txt: set up git to read it from that
    > file when pushing. Never print the token, and don't copy it into any file.

## Common problems

??? warning "The conversation is long and the agent gets worse"
    Ask it to write down what the project does so far and what you want next, then
    start a clean session with `/new`:

    > Write a short summary of the project and what we want to add next to NOTES.md.

    In the new session:

    > Read NOTES.md. Let's continue.

??? warning "The link to the app doesn't open"
    Tell the agent exactly what you see, for example *"The link says 404"* or *"The
    page doesn't load"*. If it gave you a `localhost` link, remind it that you are on
    your laptop and the app runs on the cluster node.

??? warning "The agent changed things I didn't ask for"
    Take back the last change with `/undo`. Or ask:

    > Show me what changed since the last commit.

    > Throw away all changes since the last commit.

??? warning "The push fails with *403* or *Permission denied*"
    The token is wrong, or it has expired. Check that it has access to this
    repository, with **Contents: Read and write**. Or create a new token and paste it
    into the token file instead of the old one.
