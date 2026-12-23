# Project Zomboid files for pziOS

> **This repository is a template, not an installer.** It provides a GitHub Actions workflow to download Project Zomboid files for pziOS; it does not create or install a macOS app.

## Before you start

**Use a private copy:** Don’t run the workflow in this public repository, since its artifact **WILL** be accessible to people who can view the repo. **Use this template** to create a new **private** repository.

If you do not know how to copy the template on mobile, go to the web version of github, should be green and say copy template

**DOUBLE CHECK YOU MADE IT PRIVATE**

## Download the game files

1. **Add your Steam password:** In your new repo, go to **Settings (settings is in github browser not the app) → Secrets and variables → Actions → New repository secret**. Name it `STEAM_PASSWORD`. Use an account that owns Project Zomboid. put your steam password in the new variable. 

2. **runing the workflow:** Go to **Actions → Download Steam Files → Run workflow**. Enter your Steam username and current Steam Guard code.
(Note: When entering your steam guard make sure its new and timer is reset. People with access to the repo can see workflow inputs, including that code. thats another reason we dont do it here)

3. **Getting the files:** The workflow downloads the pinned Project Zomboid 42.22.2 macOS depot. When the run finishes, download the `pzios-game-files` artifact from its summary, extract it, and use the `pz_files` folder with pziOS. Keep the artifact private. 
(Note: the .zip files will work when opening from pzios)

Note: some actions require you to use the web instead of the app. **Nothing gets sent to me, stolen, or gets published.** you can look at the code if your worried. only steamCMD gets set your info.

**Don’t redistribute the game files.**

**Enjoy :)**
