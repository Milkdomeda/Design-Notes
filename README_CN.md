<p align="center">
  <a href="README.md" lang="en">English</a> &nbsp;·&nbsp; <strong>简体中文</strong> &nbsp;·&nbsp; <a href="RIGHTS.md">版权声明</a> &nbsp;·&nbsp; <a href="PRIVACY.md">隐私说明</a>
</p>

![Design Notes 封面，左侧在 iPad 上手绘减速器，右侧是 Mac 上的三维模型](assets/cover.jpg)

<p align="center">
  <a href="https://github.com/Milkdomeda/Design-Notes/issues/1"><strong>🚀 申请 Design Notes 内测</strong></a><br>
  在招募帖下留言，说说你最想用它解决的一个机械设计问题。
</p>

[下载 Mac 连接器](https://designnotes.pages.dev/) · Text-to-CAD 一键配置与手动安装 · [Codex](CAD_CN.md#codex) · [WorkBuddy](CAD_CN.md#workbuddy)

<h1 align="center">边说，边画，边改。</h1>

<p align="center">
  在 iPad 上用 Apple Pencil 画草图，随手说出设计要求。<br>
  Mac 上的 AI 智能体完成 CAD 建模，再把模型传回 <strong>Design Notes</strong>，供你查看和修改。
</p>

## 保留底座，换一副夹爪

这套夹具原来夹持圆件。现在要夹紧一个三角形工件，让它始终居中，同时保留原来的底座和丝杆。

<p align="center">
  <img src="assets/demos/vise-redesign.gif" alt="在 iPad 上截取夹具俯视图，画出三角形，点选中心线并提交。新夹爪在原底座上同步开合。">
</p>

轻点三维视图里的**相机**，把当前视角截到画布上。用 Apple Pencil 描出三角形，指明中心线，再画两支箭头表示夹紧方向。提交后，对照草图查看新夹爪，再看双向丝杆如何带动它们同步开合。

## 从一张手绘草图到行星减速器

### 1. 一边画，一边讲清每个尺寸

打开录音，依次画出轴和齿轮。Design Notes 把语音、笔迹和点选动作放在同一条时间轴上。当你说「这根轴」时，智能体可以结合当时的落笔位置判断你指的是哪一根。

<p align="center">
  <img src="assets/demos/sketch-and-speak.gif" alt="随着录音波形变化，减速器草图一笔笔完成，随后点按发送。">
</p>

### 2. 把草图发给 Mac

点按**发送**，已配对的 Mac 就会收到手记。智能体用 Text-to-CAD 建出两级行星减速器。补充一句「行星齿轮只留一级」，Mac 就会把修改后的 STEP 文件传回 iPad。

<p align="center">
  <img src="assets/demos/ipad-mac-step.gif" alt="草图与录音从 iPad 传到 Mac，两级行星减速器改为一级。齿轮转动后，STEP 文件传回 iPad。">
</p>

### 3. 隐藏叶轮，查看内部齿轮

点按**查看三维模型**，选中并隐藏叶轮，就能看到下方的齿轮组。旋转装配体，点选面、边或零件，在同一个对话里继续说明下一处修改。

<p align="center">
  <img src="assets/demos/inspect-gearbox.gif" alt="打开回传的减速器，选中并隐藏叶轮，放大查看内部的行星齿轮。">
</p>

## 围绕已有夹具设计射频屏蔽箱

把夹具的俯视图和侧视图放到画布上，沿着夹具画出托盘和箱体，标明间距，再补上天线和内衬。看最后的开门动作，托盘会跟着箱门一起滑出。

<p align="center">
  <img src="assets/demos/shield-box.gif" alt="在 OTA 测试夹具的两个视图上绘制屏蔽箱，随后展示回传的模型和托盘随箱门滑出的过程。">
</p>

<details>
<summary><strong>iPad 和 Mac 之间传递了什么？</strong></summary>

| 方向 | 内容 |
| --- | --- |
| iPad → Mac | 点按发送，提交草图、录音、转录文字和点选记录。还可以附上照片、参考图纸和文字说明。 |
| Mac → iPad | 在原手记里查看智能体的提问、预览图和 STEP 模型。也可以重新打开之前的模型，对照修改前后的差异。 |

</details>

---

**演示说明**　无声动图由 iPad 录屏、笔迹回放和 CAD 动画剪辑而成。文件传输和机构运动以动画示意，建模等待时间已压缩。

**项目体验**　Design Notes 是一款面向机械设计的多模态输入应用，采用闭源方式开发。Mac 连接器可从 Releases 下载。iPad 应用源码和 CAD 文件未公开。如需预约演示或咨询授权，可在 Issues 中简述使用场景。请勿公开上传图纸或保密信息。

[Milkdomeda](https://github.com/Milkdomeda) &nbsp;·&nbsp; [相关项目 · AI Mechanical 3DCAD Design Agent](https://github.com/Milkdomeda/ai-mechanical-3dcad-design-agent) &nbsp;·&nbsp; [© 2026 Milkdomeda 保留所有权利](RIGHTS.md)
