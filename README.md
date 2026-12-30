# 游戏渲染与性能优化学习记录（Unity Rendering & Performance Notes）

持续沉淀 Unity 渲染原理、Draw Call / SetPass 降低、合批策略、内存与 GC 优化等交互式学习笔记与真实实战复盘，托管于 GitHub Pages。

- [学习记录总目录（notes.html）](https://kkjusdoit.github.io/unity-rendering-tutorial/notes.html)

## 收录专题

### 01 · 一条水道的诞生：Unity 渲染交互教程（2026-12-11）

以一条水道的绘制为例，用 12 个步骤解释遮罩、距离场、逐像素上色、Mesh、UV、透明混合与场景合成。

- [打开交互教程](https://kkjusdoit.github.io/unity-rendering-tutorial/)
- [阅读文字教程](https://kkjusdoit.github.io/unity-rendering-tutorial/guide.html)
- [Markdown 讲义](unity-rendering-tutorial.md)

### 02 · 从 2,070 到 660 Draw Calls：性能优化小白实战全书（2026-12-25）

基于 Unity 6 URP 真实 Frame Debugger 抓帧与多轮实测，面向零基础读者讲清 Draw Call、SetPass、SRP Batcher vs GPU Instancing、Render Queue 拉链穿插（Queue 3000 → 3001）与 C# GC 止血，内嵌互动模拟器、工况对比看板、前后对比图及 7 关回归拼图。

- [打开互动报告](https://kkjusdoit.github.io/unity-rendering-tutorial/drawcall-optimization/)
- 文件位置：[`drawcall-optimization/index.html`](drawcall-optimization/index.html)

### 03 · 绘制调用少了 84%，为什么还会卡？（2026-12-30）

从 PixelFlow 的 19 次改动和 4,435 帧 Android 记录，学习如何分开量化绘制、脚本、托管分配和物理开销。可以切换阴影与本体合批，逐帧检查第 2066 关的长帧，对比三关的 P95 和实显帧率，并下载验收模板。

- [打开零基础互动教材](https://kkjusdoit.github.io/unity-rendering-tutorial/pixelflow-performance/)
- [直接查看同包真机对照](https://kkjusdoit.github.io/unity-rendering-tutorial/pixelflow-performance/#phone)
- [离线单页源文件](pixelflow-performance/index.html)

## 后续新增约定

- 新专题统一放在独立子目录 `<topic-slug>/index.html`（离线自包含、尽量零外部依赖），不覆盖已有专题链接。
- 同步在 `notes.html` 与本 `README.md` 增加条目，推送到 `main` 分支后 GitHub Pages 自动发布。

> 本仓库仅包含学习笔记、简化原理演示与报告文档，不包含完整 Unity 工程源码。
