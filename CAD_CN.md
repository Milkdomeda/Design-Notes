# 配置 Text-to-CAD

[下载连接器](https://designnotes.pages.dev/) · [English](CAD.md) · [Codex](#codex) · [WorkBuddy](#workbuddy)

仅在需要三维建模时配置。配对、存档和图文对话都可以不装 CAD。只需配置你使用的智能体，安装前请核对第三方工具来源。

## Codex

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

绿色实心方块表示已检测到本地配置，橙色空心方块表示需要配置。问号表示暂时无法核实，请先重新检查。使用自定义安装路径时，先核对上面的文件位置。

在 iPad 发送「50 × 30 × 5 毫米的板，中心有一个直径 6 毫米的通孔」，收到后打开 STEP 验证。设计需求默认建模，想先讨论可说「暂不建模」。如果缺少关键尺寸，智能体可能先询问。
