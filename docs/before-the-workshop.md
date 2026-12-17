# Before the workshop

Please go through these steps before the workshop. It takes about 15 minutes. Step 4 is
only for people who don't see the opencode tile, and step 5 is optional.

If something doesn't work (no email with the key, you can't log in, or opencode doesn't
show up even after step 4), write to
[ludek.svoboda@ff.cuni.cz](mailto:ludek.svoboda@ff.cuni.cz) before the workshop and we
will sort it out.

## 1. Create a GitHub account

If you don't have one yet, create it at [github.com](https://github.com/). You will put
your workshop project on GitHub.

## 2. Get your API key

The API key lets the AI agent use the university models.

1. Go to [openwebui.hpc.cuni.cz](https://openwebui.hpc.cuni.cz/) and log in with CAS.
   Your first login also registers you.
2. You get an email with your API key. It may arrive at your university address
   (`your-uk-number@cuni.cz`), not at the address you usually use.

!!! warning "Keep the key safe"
    The key works like a password: store it somewhere safe and don't share it with
    anyone. You need it at the workshop, but you can use it before, and it is yours to
    keep afterwards.

## 3. Log in to the server

1. Go to [hpc.troja.mff.cuni.cz:8000](https://hpc.troja.mff.cuni.cz:8000/) and log in.
2. Type `16G` into the **Memory** field (marked in red below), then click the orange
   **Start** button. Leave the other fields as they are.

    ![The Memory field on the start page](assets/setup-memory-field.png)

    The extra memory is needed only if you install opencode in step 4, but it does no
    harm otherwise, and this way you don't have to restart the server.

3. After a moment you see the launcher, a page with tiles. Look for the **opencode**
   tile:

    ![The launcher with the opencode tile circled](assets/setup-opencode-tile.png)

If you see the opencode tile, skip step 4.

## 4. Only if there is no opencode tile: install opencode

1. In the launcher, click the **Agentic Platforms** tile:

    ![The launcher with the Agentic Platforms tile circled](assets/setup-agentic-platforms-tile.png)

2. Choose **OpenCode** and follow the steps. When you are asked for an API key, paste
   the key from step 2.
3. When the installation is done, restart the server so that the new tile shows up:
    1. In the menu, choose **File → Hub Control Panel** and click **Stop My Server**.
    2. Click **Start My Server**, type `16G` into **Memory** again, and click
       **Start**.

The **opencode** tile is now in the launcher. If the installation stops with an error,
see the
[Agentic Platforms documentation](https://www.hpc.cuni.cz/chimera/agentic-platforms/#install-and-update).

## 5. Optional: try opencode

Only if you want to look around before the workshop. We will set this up together
at the workshop, so if you get stuck, just leave it.

1. Create a project folder, for example `test_opencode`: in the file browser on the
   left, click the **New Folder** button, or right-click and choose **New Folder**.

    ![The file browser on the left, with the New Folder button and the New Folder menu item marked](assets/setup-new-folder.png)

2. Click the **opencode** tile and [enter your project folder](index.md#open-opencode).
3. If opencode asks for an API key, paste the key from step 2.

## 6. On the day

- Bring your own laptop, fully charged, and its charger if you can.
- [How to get to the venue](https://rse.cuni.cz/RSE-53.html)
