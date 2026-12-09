# Before you start

The instructor shows you how to log in to the workshop environment. The models run
through the university AI sandbox (e-INFRA / CUNI).

## Get the materials

Open a terminal and clone the training materials:

```bash
cd ~
git clone https://github.com/rse-cuni/training-materials.git
```

The files for this workshop are in `~/training-materials/AI-Assisted-Coding-Workshop/`.

## Tell git who you are

Every saved checkpoint (a *commit*) records who made it. Set your name and email once:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Use the email of your GitHub account if you have one.

## One folder for each exercise

Each exercise has its own **project folder**. Creating it is the **first step of every
exercise**, so don't do it now. You create the folder, and if the exercise needs
materials, you copy them in. It looks like this:

```bash
mkdir ~/exercise_one
cp ~/training-materials/AI-Assisted-Coding-Workshop/firstSteps/* ~/exercise_one/
```

Each exercise page gives you the exact commands.

!!! question "Why copy instead of working in the cloned folder?"
    The agent reads everything in the folder it runs in. In a small folder with only the
    exercise files, it sees just the task, like in a real project. The original also
    stays clean, so you can copy it again if something goes wrong.

## Open opencode in a project folder { #open-opencode }

1. Go to the main page, [hpc.troja.mff.cuni.cz:8000](https://hpc.troja.mff.cuni.cz:8000/),
   and click the **opencode** tile.
2. You are asked for a **Project directory**.

    On this site, `yourusername` is a placeholder. In your prompt you see **your own
    username** in its place, and it is different for everyone. Leave it as it is and
    only put the name of your project folder **after the last `/`**. If there is already
    something after the last `/`, replace it.

    The prompt looks like this:

    ```text
    Project directory: /home/yourusername/
    ```

    Change it to, for example:

    ```text
    Project directory: /home/yourusername/exercise_one
    ```

3. Press ++enter++.

opencode keeps your conversations separately for each folder. If you opened it in the
wrong folder, close it and start again with the right one.

## Optional: opencode on your own computer

We will not do this today. It is here for after the workshop.

??? note "Install opencode and connect it to the university models"

    !!! tip "Let an agent help you with the setup"
        opencode comes with a few **free models that work without any setup**. Choose
        one with `/models` and ask it to help you write the config file below. Setting
        up your own tools is a good first task for an agent.

        These free models run outside the university. Don't give them sensitive,
        personal or unpublished data.

    The API key you got at the workshop also works in opencode on your own computer.
    Treat it like a password: don't share it.

    **1. Install opencode**

    === "macOS / Linux"

        ```bash
        curl -fsSL https://opencode.ai/v2/install | bash
        ```

    === "Windows"

        Download the **Windows CLI binary** (zip) or the **Windows Desktop app** from the
        [opencode docs](https://opencode.ai/docs/). Windows package managers such as
        Scoop or Chocolatey are not supported.

    **2. Store your key in an environment variable**

    === "macOS / Linux"

        Add this line to `~/.bashrc` or `~/.zshrc`, then open a new terminal:

        ```bash
        export LITELLM_API_KEY="sk-..."
        ```

        List the models your key can use:

        ```bash
        curl -s -H "Authorization: Bearer $LITELLM_API_KEY" \
          https://litellm.hpc.cuni.cz/v1/models
        ```

    === "Windows"

        Run this in PowerShell, then open a new terminal:

        ```powershell
        setx LITELLM_API_KEY "sk-..."
        ```

        List the models your key can use:

        ```powershell
        curl.exe -s -H "Authorization: Bearer $env:LITELLM_API_KEY" https://litellm.hpc.cuni.cz/v1/models
        ```

    **3. Add the university models to the config**

    Create `~/.config/opencode/opencode.json`. Replace `MODEL-ID` with an `id` from the
    list above, and add one entry for each model you want:

    ```json
    {
      "$schema": "https://opencode.ai/config.json",
      "providers": {
        "litellm": {
          "name": "CUNI LiteLLM",
          "env": ["LITELLM_API_KEY"],
          "package": "@opencode/ai/providers/openai-compatible",
          "settings": {
            "baseURL": "https://litellm.hpc.cuni.cz/v1"
          },
          "models": {
            "MODEL-ID": { "name": "MODEL-ID" }
          }
        }
      }
    }
    ```

    Start `opencode` in a project folder and pick the model with `/models`.

    !!! info "Which models are free"
        All models you can use with your CUNI key are free. Only the Anthropic models have
        usage limits, and your key may not include them at all.

        If your key leaks, ask for a new one at `ai-sandbox-l@cuni.cz`. To get a personal
        e-INFRA key, see the
        [e-INFRA AI API docs](https://docs.cerit-sc.cz/en/docs/ai-as-a-service/ai-api).
