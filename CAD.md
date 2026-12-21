# Set up Text-to-CAD

[Download Connector](https://designnotes.pages.dev/en/) · [简体中文](CAD_CN.md) · [Codex](#codex) · [WorkBuddy](#workbuddy)

Optional for 3D modeling. Pairing, archiving and text or image chat work without CAD. Set up only the agent you use. Review third-party tools before installing them.

## Codex

1. Open Plugins in the Mac app that runs Codex. Find text-to-cad by earthtojake, install it and make sure it is enabled. If it is already installed, check its switch first.

2. In Terminal, check the command used by Connector. If the version appears, skip the installation step.

   ```sh
   ~/.local/bin/cad --version
   ```

3. Only if the command is missing, install uv from its official guide and run the following command. Check the version again.

   ```sh
   UV_TOOL_BIN_DIR="$HOME/.local/bin" uv tool install cad
   ```

4. Restart Codex. In Connector, choose Check Again next to Codex. If the plugin is missing from the catalog, follow the publisher’s Codex CLI instructions to add the earthtojake marketplace and text-to-cad@earthtojake. Avoid duplicate installs.

[Text-to-CAD installation](https://github.com/earthtojake/text-to-cad/blob/main/docs/install.md#codex) · [Install uv](https://docs.astral.sh/uv/getting-started/installation/)

## WorkBuddy

1. WorkBuddy uses a local skill and command. If cad is already in Skills, enable automatic use. Otherwise download the publisher’s latest ZIP below, unzip it and review skills/cad. Copy the entire cad folder, including references, into ~/.workbuddy/skills/ using Finder → Go → Go to Folder. Create missing folders and keep any existing installation.

2. Confirm that ~/.workbuddy/skills/cad/SKILL.md exists. In Terminal, check the WorkBuddy command. If it prints a version, skip the installation step.

   ```sh
   ~/.workbuddy/bin/cad --version
   ```

3. Only if missing, install uv from the official guide and install a separate command for WorkBuddy. Check the version again.

   ```sh
   UV_TOOL_DIR="$HOME/.workbuddy/tools" UV_TOOL_BIN_DIR="$HOME/.workbuddy/bin" uv tool install cad
   ```

4. Reopen WorkBuddy and sign in. In Skills, confirm cad is available for automatic use. If prompted, decide whether to grant Connector Accessibility access to operate other apps. Choose Check Again next to WorkBuddy.

[Review cad](https://github.com/earthtojake/text-to-cad/tree/latest/skills/cad) · [Skill source ZIP](https://github.com/earthtojake/text-to-cad/archive/refs/heads/latest.zip) · [WorkBuddy Skills](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) · [Install uv](https://docs.astral.sh/uv/getting-started/installation/)

## Verify on iPad

A solid green cube means Connector found the local configuration. An orange outline links to setup. A question mark means the check was inconclusive. Recheck before reinstalling. For custom paths, verify the locations above.

To test, send “A 50 × 30 × 5 mm plate with a centered Ø6 mm through hole” from the iPad and check the STEP file that comes back. Design requests default to modeling. Say “Discussion only, no model yet” to skip it. Missing critical details can prompt a question.
