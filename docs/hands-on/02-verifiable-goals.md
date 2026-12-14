# Hands-on 2 · Verifiable goals

An agent needs to know **how it can tell that it is done**. Without a yardstick it
guesses and reports "done". With a yardstick it can test its own work, see that it is
not there yet, and keep improving in a loop, without you.

You give the agent the **same task three times**: with no reference picture, with the
picture, and with the picture and a test it can run. Each time you watch what it does.
Then the instructor shows a fourth way: the same task as a `/goal`.

![The reference image: a sunset over mountains and a lake](../assets/reference.png){ width="280" }

!!! warning "You won't wait for run 3 to finish"
    With a test, this task can run for **several hours**. You start the run, watch it
    for a few rounds, and **stop it when the instructor tells you**.
    The point is to see what happens inside the session. The instructor shows finished
    results that were prepared in advance.

??? note "Part 1: Set up the project folder"

    [Create a folder](../index.md#one-folder-for-each-exercise) called `exercise_two`
    in your home folder.

    [Open opencode](../index.md#open-opencode) with the **opencode** tile, and set the
    last part of the project directory to `exercise_two`. `yourusername` stands for
    your own username:

    ```text
    Project directory: /home/yourusername/exercise_two
    ```

    Choose a model with `/models`. Use the **same model** for all three runs.

    Copy only the picture into the project. The test comes later, only for the run
    that uses it:

    > Copy reference.png from ~/training-materials/AI-Assisted-Coding-Workshop/verifiableGoals/
    > into this folder. Copy nothing else.

    Start a clean session for run 1, so the copying is not part of it:

    ```text
    /new
    ```

    !!! tip "Type the `@` yourself"
        In the prompts from run 2 on, don't paste `@reference.png`. Type `@ref` and pick the file
        from the list, so opencode really attaches the picture.

??? note "Part 2: Run 1, no reference"

    Start with a general request, without the picture:

    ```text
    create me a svg of sunset landscape style
    ```

    When the agent says it is done, open the SVG it made and put it next to
    `reference.png`. How close is it?

    !!! info "General or specific?"
        Say you had something specific in mind, like `reference.png` here, but you gave
        the agent only a vague description. It made *a* sunset, probably not *your*
        sunset. The same happens with a script, an app or anything else. If you need
        something specific, say exactly what, or show an example. If you only need
        something that works or looks good in general, a short request can be enough.

??? note "Part 3: Run 2, the same prompt with the reference picture"

    Clean up first, so this run starts from scratch. Ask the agent:

    > Delete all the files in this folder except reference.png.

    Then start a clean session:

    ```text
    /new
    ```

    Now the same request, plus the picture as specific context:

    ```text
    create me a svg of sunset landscape style, match it close as possible to @reference.png
    ```

    This run is usually short. When the agent says it is done, open the SVG it made and
    put it next to `reference.png` again. Is it closer than run 1?

    !!! info "Can the model see the picture?"
        Not every model can read images. If yours can't, it only guesses from the file
        name and your words. A test it can run helps here (that is run 3): the score
        tells it whether it is getting closer, even if it can't see the picture.

??? note "Part 4: Run 3, the same prompt with a test"

    Clean up again, and this time add the test:

    > Delete all the files in this folder except reference.png.

    > Copy score.py from ~/training-materials/AI-Assisted-Coding-Workshop/verifiableGoals/
    > into this folder.

    `score.py` draws an SVG and compares it with `reference.png` pixel by pixel. The
    score is PSNR in dB: **higher is better**. An empty picture scores about 4. It also
    checks the rules: at most 30 000 bytes and 200 elements, no embedded pictures, no
    scripts.

    Then start a clean session:

    ```text
    /new
    ```

    Now the same prompt, plus a definition of done and a way to check it:

    ```text
    create me a svg of sunset landscape style, match it close as possible to @reference.png The task is done when it prints SCORE >= 25.00 with no rule violation. You can test your result with uv run score.py drawing.svg
    ```

    **Watch the session.** Look for:

    - **The loop:** the agent changes the drawing, runs `score.py`, reads the score, and
      tries again. This is *hill climbing*: each round it keeps what made the score better.
    - **Its own tools:** does it write helper scripts, for example to compare parts of the
      picture or to find the main colours?
    - **The context:** every round adds to the conversation. See how fast the context
      fills up.

    When the instructor says so, press ++esc++ to stop it.

    !!! tip "The agent can write the test too"
        Here the test was ready. In your own work, you can ask the agent to write it.
        Describe the task, and ask for a way to check it before any work starts:

        > I want to *(your task)*. Before you start, write a test you can run yourself
        > that shows how close you are to this goal. Explain in plain words what the
        > test checks. Then work until it passes.

        If the explanation doesn't match what you want, say so before the agent starts:
        with a wrong test, it works hard towards the wrong goal.

??? note "Part 5: Run 4, the same prompt as a `/goal` (the instructor shows it)"

    The opencode on the cluster doesn't have the `/goal` command yet, so the instructor
    runs this one on their own laptop. You only watch.

    The instructor gives the prompt from run 2, but as a goal, in a clean folder with
    only `reference.png`:

    ```text
    /goal create me a svg of sunset landscape style, match it close as possible to @reference.png
    ```

    With `/goal` the agent keeps working towards the goal over many rounds, instead of
    stopping after one answer. But it has no score this time.

    **Watch the session.** How does the agent decide whether it is getting closer? Does it
    build its own way to compare with the picture?

??? note "Part 6: The finished results"

    The instructor shows the results of all four runs, prepared in advance. Compare:

    | | Run 1: no reference | Run 2: with the picture | Run 3: with a test | Run 4: `/goal` |
    |---|---|---|---|---|
    | How long the agent worked | | | | |
    | Looks like the picture? | | | | |

    One more question: **did the agent reach the score honestly?** An agent that has to
    reach a number sometimes "fixes" the test instead of the work, for example by
    changing `score.py`. Always check the yardstick itself.

## What you have now

- [ ] Run the same task with no reference, with the picture, and with a test
- [ ] Seen the same task as a `/goal`
- [ ] Watched an agent improve its work in a loop with a score

## Common problems

??? warning "`uv: command not found`"
    <!-- TODO: check whether uv is installed in the workshop environment. -->
    Ask the agent to install the packages with pip:

    > uv is not installed. Install cairosvg, numpy and pillow with pip install --user.

    In the run 3 prompt, write `python3 score.py drawing.svg` instead of `uv run ...`.

??? warning "`RULE VIOLATION`"
    The score is 0. The reason is printed above it: the file is too big, it has too many
    elements, or it embeds a picture.
