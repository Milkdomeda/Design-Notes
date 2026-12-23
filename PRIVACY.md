# Design Notes 设计手记 · 隐私说明 / Privacy Notice

[English](#english) · 生效范围为 iPad 测试版与配套的 Mac 端「设计手记连接器」。更新于 2026 年 12 月 23 日。

### 手记与权限

笔迹、录音、转录、底图、附件和模型保存在 iPad 上。麦克风用于录音，语音识别在设备上完成，可能需下载语言资源。相机只用于扫码配对，本地网络用于发现和连接 Mac。可以在系统设置中更改权限。

使用 Mac 补转或重新转录时，经你确认的录音会加密传至已配对的 Mac，在本地识别。连接器在处理结束后清理临时音频。这一步不会向智能体发送内容。分享转录诊断仅包含系统及构建版本、片段参数和识别状态，不含录音或文字。

### 存档与导出

仅存档会把这份手记连同原音、底图原件和历史操作保存到配对的 Mac，不会发起 AI 对话。导出的 ZIP 也含原始资料。分享前请核对内容和接收人。

### 使用 AI 对话

每台 Mac 上的 Codex 与 WorkBuddy 分别授权。点「同意并发送」或在离线时点「同意并排队」后，连接可用时 Mac 保存手记和本轮附件，可将标题、文字、画板、转录、动作、图片、附件内容和三维指示交给你选择的 Codex（OpenAI）或 WorkBuddy 处理。桌面对话和标题可在两端同步。处理可能在云端进行，受所用账号、工具权限和服务商政策约束。请勿提交机密资料。

选择 WorkBuddy 时，连接器会在 Mac 的项目目录保存本轮资料，使用辅助功能控制 WorkBuddy 窗口，并通过本机剪贴板临时粘贴指向资料的短消息。连接器会尝试恢复原剪贴板。如你已复制新内容，会保留新内容。仅存档或使用 Codex 不需要这项辅助功能权限。

### 可选的 CAD 配置

在 Mac 上确认「一键配置」后，连接器可能从 GitHub、Astral、清华大学开源软件镜像站或 PyPI 下载工具和依赖。下载服务可能收到 IP 地址和所请求的文件名。连接器会在 Mac 上校验下载文件并用示例模型测试环境，配置过程无需上传手记。

### 撤回与删除

撤回会停止新的 AI 提交和标题同步。已排队的内容仍可能在重连时发送，请在对话里另行取消。可在本机手记列表删除手记。Mac 存档、导出文件、备份和服务商的对话记录需分别管理。

### 反馈与内测

设计手记不投放广告，也不进行跨应用跟踪。TestFlight 可向开发者提供测试数据、崩溃和反馈。邮件仅用于处理反馈和隐私请求。请勿在公开申请帖中留下联系方式、配对信息或图纸。

设计手记无需单独注册账号。配对凭据保存在设备钥匙串中，用于识别配对设备。解除配对不会删除既有副本。打开 Mac 的对话列表或预览时，所选的对话信息会回到配对的 iPad。使用 AI 时请先检查 Mac 的账号和工作目录，工具可能按当前权限读写项目文件。使用 OpenAI 服务请参阅 [OpenAI 隐私政策](https://openai.com/policies/privacy-policy/) 和所用账号的设置。

本地数据保留到你删除或清理为止。可以在「更多 → 设置 → 隐私与支持」撤回新的 AI 发送授权，在「更多 → 设置 → 存储管理 → 清除打包缓存」清理导出缓存。你主动发送的反馈可能包含邮箱、设备版本和附件，我们会在处理问题所需期间保留。需要查询、更正或删除开发者收到的反馈，请联系 [gyx929@gmail.com](mailto:gyx929@gmail.com)。不要附密码、验证码或私人对话。

[内测申请（GitHub 公开评论）](https://github.com/Milkdomeda/Design-Notes/issues/1)由 GitHub 托管。请使用 GitHub 的编辑或删除功能管理自己的评论。通过 TestFlight 提交的反馈和诊断信息也受 [Apple 的说明](https://testflight.apple.com/)约束。

## English

Updated December 23, 2026. Applies to the iPad beta and its Design Notes Connector companion on Mac.

### Notes and permissions

Your iPad stores strokes, recordings, transcripts, backgrounds, attachments and models. Speech recognition runs on device and may require a language download. The microphone records your narration, the camera scans pairing codes and local network access connects to your Mac. You can change permissions in Settings.

If you choose Mac transcription, the approved audio is encrypted in transit to your paired Mac for local recognition. Connector removes temporary audio when processing ends. No content goes to an agent in this step. Shared diagnostics include only system and build versions, clip parameters and recognition status, without audio or transcripts.

### Archives and exports

Archive Only saves this note, including original audio, background files and edit history, on the paired Mac without starting an AI chat. Exported ZIP files also contain original material. Check the contents and recipient before sharing.

### AI conversations

Codex and WorkBuddy have separate permissions on each paired Mac. When you tap Allow and Send, or Allow and Queue while offline, your Mac saves the note and attachments once connected. It can share titles, text, board images, transcripts, actions, images, attachment contents and 3D pointers with the service you select, Codex (OpenAI) or WorkBuddy. Desktop chats and titles may sync between devices. Processing may occur remotely under your account, tool permissions and provider policies. Avoid confidential material.

For WorkBuddy, the connector saves the request materials in your Mac project folder. It uses macOS Accessibility to operate the WorkBuddy window and the local clipboard to paste a short message pointing to those files. It attempts to restore the previous clipboard unless you have copied something new. Saving a copy or using Codex does not require this permission.

### Optional CAD setup

If you confirm CAD setup on your Mac, the connector may download tools and dependencies from GitHub, Astral, the Tsinghua University open source mirror or PyPI. Download services may receive your IP address and the names of the files requested. The connector verifies the downloads and tests the setup with a sample model on your Mac. Setup does not require uploading your notes.

### Withdrawal and deletion

Withdrawing stops new AI submissions and title syncing. Cancel queued messages separately in chat or they may send on reconnection. Delete notes from the local library. Manage Mac archives, exported files, backups and provider conversations separately.

### Feedback and beta

Design Notes has no ads or cross-app tracking. TestFlight can share beta metrics, crashes and feedback with the developer. Email is used to handle feedback and privacy requests. Keep contact details, pairing information and designs out of public comments.

Design Notes does not require a separate account. Pairing credentials are stored in the device keychain to recognize paired devices. Unpairing does not erase existing copies. Browsing or previewing Mac conversations sends the requested conversation information to your paired iPad. Check the account and working folder on your Mac before using AI. Tools may read or write project files within their permissions. For OpenAI services, see the [OpenAI privacy policy](https://openai.com/policies/privacy-policy/) and your account settings.

Local data remains until you delete or clear it. Withdraw permission for new AI submissions in More → Settings → Privacy and Support. Clear export caches in More → Settings → Storage → Clear Package Cache. Feedback you send may include your email address, device versions and attachments. We keep it for the time needed to address your request. Contact [gyx929@gmail.com](mailto:gyx929@gmail.com) for access, correction or deletion of feedback received by the developer. Never include passwords, verification codes or private conversations.

[Beta applications](https://github.com/Milkdomeda/Design-Notes/issues/1#user-content-english) are public GitHub comments. Use GitHub to edit or delete your own comment. Feedback and diagnostics through TestFlight are also subject to [Apple’s TestFlight terms](https://testflight.apple.com/).
