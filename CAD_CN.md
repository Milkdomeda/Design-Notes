# 配置 Text-to-CAD

[下载连接器](https://designnotes.pages.dev/) · [English](CAD.md) · [Codex](#codex) · [WorkBuddy](#workbuddy)

仅在需要三维建模时配置。配对、存档和图文对话都可以不装 CAD。只需配置你使用的智能体，安装前请核对第三方工具来源。

## Codex

### 在连接器中一键配置

先在 Mac 上安装 Codex 桌面应用。使用连接器 0.5.13 或更新版本时，在 Codex 下点「一键配置」，核对后点「开始配置」。配对前可从「配置三维建模（可选）」进入。全程无需打开终端。首次下载约 300 MB，请至少留出 3 GB 空间。建模测试通过后，重开 Codex，回到连接器点「重新检查」。看到绿色方块即可跳过手动步骤。连接器通过 Codex 桌面应用自带的工具注册插件，无需再去商店重复安装。

### 手动安装

1. 在 Mac 的 Codex 桌面端打开「插件」，搜索 text-to-cad，核对来源 earthtojake，安装并启用。已安装时先检查启用开关。

2. 在 Mac「终端」检查连接器使用的命令。若已显示版本号，跳过下一步。

   ```sh
   ~/.local/bin/cad --version
   ```

3. 仅当缺少该命令时，按下方官方说明安装 uv，再执行以下命令，完成后重新检查版本。

   ```sh
   UV_TOOL_BIN_DIR="$HOME/.local/bin" uv tool install cad
   ```

4. 重开 Codex，在连接器的 Codex 行点「重新检查」。商店找不到时，可按作者的 Codex CLI 说明添加 earthtojake 市场和 text-to-cad@earthtojake，避免重复安装。

[作者安装说明](https://github.com/earthtojake/text-to-cad/blob/main/docs/install.md#codex) · [安装 uv](https://docs.astral.sh/uv/getting-started/installation/)

## WorkBuddy

### 在连接器中一键配置

先在 Mac 上安装 WorkBuddy 桌面应用。使用连接器 0.5.13 或更新版本时，在 WorkBuddy 下点「一键配置」，核对后点「开始配置」。配对前可从「配置三维建模（可选）」进入。全程无需打开终端。首次下载约 300 MB，请至少留出 3 GB 空间。建模测试通过后，重开 WorkBuddy，回到连接器点「重新检查」。看到绿色方块即可跳过手动步骤。连接器会安装本地 cad 技能和专用命令。登录后在「技能」中检查是否允许自动调用。用于投递消息的辅助功能权限需另行决定。

### 手动安装

1. WorkBuddy 使用本地技能和命令。若「技能」中已有 cad，请允许自动调用。若没有，从下方下载作者发布的 ZIP，解压并检查 skills/cad。用 Finder「前往 → 前往文件夹」打开 ~/.workbuddy/skills/，缺少目录时先创建。把包含 references 的整个 cad 文件夹复制进去，保留已有安装。

2. 确认存在 ~/.workbuddy/skills/cad/SKILL.md。在「终端」检查 WorkBuddy 的专用命令。若已显示版本号，跳过下一步。

   ```sh
   ~/.workbuddy/bin/cad --version
   ```

3. 仅当缺少命令时，按官方说明安装 uv，再用以下命令为 WorkBuddy 单独安装 cad，完成后重新检查版本。

   ```sh
   UV_TOOL_DIR="$HOME/.workbuddy/tools" UV_TOOL_BIN_DIR="$HOME/.workbuddy/bin" uv tool install cad
   ```

4. 重开 WorkBuddy 并登录，在「技能」里确认 cad 可自动调用。若提示辅助功能权限，请自行决定是否允许连接器控制其他应用。回到连接器，在 WorkBuddy 行点「重新检查」。

[查看技能](https://github.com/earthtojake/text-to-cad/tree/latest/skills/cad) · [技能源码 ZIP](https://github.com/earthtojake/text-to-cad/archive/refs/heads/latest.zip) · [WorkBuddy 技能说明](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) · [安装 uv](https://docs.astral.sh/uv/getting-started/installation/)

## 在 iPad 上验证

绿色实心方块表示已检测到本地配置，橙色空心方块表示需要检查配置。已停用时，请先在智能体里启用。问号表示暂时无法核实，请先重新检查。使用自定义安装路径时，请保留已有文件。

在 iPad 发送「50 × 30 × 5 毫米的板，中心有一个直径 6 毫米的通孔」，收到后打开 STEP 验证。设计需求默认建模，想先讨论可说「暂不建模」。如果缺少关键尺寸，智能体可能先询问。
