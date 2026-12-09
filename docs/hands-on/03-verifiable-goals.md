# Hands-on 3 · Verifiable goals

An agent needs to know **how it can tell that it is done**. Without a yardstick it
guesses and reports "done". With a yardstick it can test its own work, see that it is
not there yet, and keep improving in a loop, without you.

You give the agent the **same task three times**: as a plain prompt, with a test it can
run, and as a `/goal`. Each time you watch what it does.

![The reference image: a sunset over mountains and a lake](../assets/reference.png){ width="280" }

!!! warning "You won't wait for runs 2 and 3 to finish"
    With a test or a goal, this task can run for **several hours**. You start each of
    these runs, watch it for a few rounds, and **stop it when the instructor tells you**.
    The point is to see what happens inside the session. The instructor shows finished
    results that were prepared in advance.

??? note "Part 1: Set up the project folder"

    Create the project folder and copy the task into it:

    ```bash
    mkdir ~/exercise_three
    cp ~/training-materials/AI-Assisted-Coding-Workshop/verifiableGoals/* ~/exercise_three/
    ```

    The folder now has:

    - `reference.png` — the picture to copy
    - `score.py` — draws an SVG and compares it to the picture pixel by pixel
    - `README.md` — the rules

    The score is PSNR in dB: **higher is better**. An empty picture scores about 4.
    The rules: at most 30 000 bytes and 200 elements, no embedded pictures, no scripts.

    [Open opencode](../index.md#open-opencode) with the **opencode** tile, and set the
    last part of the project directory to `exercise_three`. `yourusername` stands for
    your own username:

    ```text
    Project directory: /home/yourusername/exercise_three
    ```

    Choose a model with `/models`. Use the **same model** for all three runs.

    !!! tip "Type the `@` yourself"
        In the prompts below, don't paste `@reference.png`. Type `@ref` and pick the file
        from the list, so opencode really attaches the picture.

??? note "Part 2: Run 1, a plain prompt"

    ```text
    create me a svg of sunset landscape style, match it close as possible to @reference.png
    ```

    This run is usually short. When the agent says it is done, open the SVG it made and
    look at it. Then score it yourself, replacing the file name with the one it created:

    ```text
    !uv run score.py drawing.svg
    ```

    Note the score.

    !!! info "Can the model see the picture?"
        Not every model can read images. If yours can't, it only guesses from the file
        name and your words. A test it can run helps here: the score tells it whether it
        is getting closer, even if it can't see the picture.

??? note "Part 3: Run 2, the same prompt with a test"

    Start a clean session and delete the SVG from run 1, so the agent starts from scratch:

    ```text
    /new
    ```

    ```text
    !rm -f *.svg
    ```

    Now the same prompt, plus a definition of done and a way to check it:

    ```text
    create me a svg of sunset landscape style, match it close as possible to @reference.png The task is done when it prints SCORE >= 35.00 with no rule violation. You can test your result with uv run score.py drawing.svg
    ```

    **Watch the session.** Look for:

    - **The loop:** the agent changes the drawing, runs `score.py`, reads the score, and
      tries again. This is *hill climbing*: each round it keeps what made the score better.
    - **Its own tools:** does it write helper scripts, for example to compare parts of the
      picture or to find the main colours?
    - **The context:** every round adds to the conversation. See how fast the context
      fills up.

    When the instructor says so, press ++esc++ to stop it.

??? note "Part 4: Run 3, the same prompt as a `/goal`"

    Clean up again:

    ```text
    /new
    ```

    ```text
    !rm -f *.svg
    ```

    This time give the plain prompt from run 1, but as a goal:

    ```text
    /goal create me a svg of sunset landscape style, match it close as possible to @reference.png
    ```

    With `/goal` the agent keeps working towards the goal over many rounds, instead of
    stopping after one answer. But it has no score this time.

    **Watch the session.** How does the agent decide whether it is getting closer? Does it
    find `score.py` by itself, or build its own way to compare with the picture?

    When the instructor says so, press ++esc++ to stop it.

??? note "Part 5: The finished results"

    The instructor shows the results of all three runs, prepared in advance. Compare:

    | | Run 1: prompt | Run 2: with a test | Run 3: `/goal` |
    |---|---|---|---|
    | Score | | | |
    | How long the agent worked | | | |
    | Looks like the picture? | | | |

    One more question: **did the agent reach the score honestly?** An agent that has to
    reach a number sometimes "fixes" the test instead of the work, for example by
    changing `score.py`. Always check the yardstick itself.

??? note "Part 6: A yardstick for your own project"

    Go back to your project from [Hands-on 2](02-explore-the-problem.md). What would
    tell the agent that a step is done? Some kinds of yardstick:

    - **Expected output:** "For `tests/input.csv` the script must print `mean = 4.2`."
    - **Reference data:** "`tests/` has two timetables. They share exactly three free
      slots: ..."
    - **A test script:** "The task is done when `pytest` passes."
    - **A sample screenshot:** "The page should look like `mockup.png`."

    Add one to your project and ask for the next step together with its definition of done:

    > Add tests/ with two small example timetables and a test that checks the free slots
    > we know are correct. Then implement the next step. You are done when the test passes.

## What you have now

- [ ] Seen the same task as a plain prompt, with a test, and as a `/goal`
- [ ] Watched an agent improve its work in a loop with a score
- [ ] Seen the finished results and checked that the yardstick was not changed
- [ ] A yardstick added to your own project

## Common problems

??? warning "`uv: command not found`"
    <!-- TODO: check whether uv is installed in the workshop environment. -->
    Install the packages with pip and run the scorer with Python:

    ```bash
    pip install --user cairosvg numpy pillow
    python3 score.py drawing.svg
    ```

    In the run 2 prompt, write `python3 score.py drawing.svg` instead of `uv run ...`.

??? warning "`RULE VIOLATION`"
    The score is 0. The reason is printed above it: the file is too big, it has too many
    elements, or it embeds a picture.
