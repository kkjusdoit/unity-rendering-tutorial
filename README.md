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

从 PixelFlow 的 19 次改动和 4,435 帧 Android 记录，学习如何分开量化绘制、脚本、托管分配和物理开销。合批后最慢帧缩短了 116 ms，P95 却变差了。切换阈值和测试顺序，亲手判断这次优化值不值得上线。

- [打开互动教材](https://kkjusdoit.github.io/unity-rendering-tutorial/pixelflow-performance/) · [入门，从一帧学起](https://kkjusdoit.github.io/unity-rendering-tutorial/pixelflow-performance/#frame)
- 进阶实验 · [定位连续慢帧](https://kkjusdoit.github.io/unity-rendering-tutorial/pixelflow-performance/#lab) · [拆解 32 批绘制](https://kkjusdoit.github.io/unity-rendering-tutorial/pixelflow-performance/#render-lab) · [复现插值错误](https://kkjusdoit.github.io/unity-rendering-tutorial/pixelflow-performance/#pool-lab) · [比较碰撞体与寻敌成本](https://kkjusdoit.github.io/unity-rendering-tutorial/pixelflow-performance/#mini-lab)
- [直接查看同包真机对照](https://kkjusdoit.github.io/unity-rendering-tutorial/pixelflow-performance/#phone)
- [离线单页源文件](pixelflow-performance/index.html)

### 04 · 31.65 MiB 的 Unity 工程，怎么拍出一整局？（2026-12-31）

对照 StackShoot VisualKit V4.8 棋盘预制体的源文件和交付副本，拆解工程剔除规则。8 个物体全部保留，4 个脚本组件只留 1 个，12 个非脚本外部资源标识仍然相同。5 个 DLL 解压合计 602 KiB，2,088 张地图经逐文件压缩却净增了 6,093 字节。内含匿名尺寸数据、计算方法与可下载的迁移验收单。

- [剔除规则与原理](https://kkjusdoit.github.io/unity-rendering-tutorial/unity-recording-kit/#strip) · [对比棋盘组件](https://kkjusdoit.github.io/unity-rendering-tutorial/unity-recording-kit/#prefab) · [判断共享贴图能否剔除](https://kkjusdoit.github.io/unity-rendering-tutorial/unity-recording-kit/#reach)
- [打开互动教材](https://kkjusdoit.github.io/unity-rendering-tutorial/unity-recording-kit/) · [入门，从一关学起](https://kkjusdoit.github.io/unity-rendering-tutorial/unity-recording-kit/#start)
- 进阶实验 · [核算 ZIP 体积](https://kkjusdoit.github.io/unity-rendering-tutorial/unity-recording-kit/#lab) · [检查动态依赖](https://kkjusdoit.github.io/unity-rendering-tutorial/unity-recording-kit/#deps) · [重绑 DLL 脚本](https://kkjusdoit.github.io/unity-rendering-tutorial/unity-recording-kit/#binding) · [变速复拍](https://kkjusdoit.github.io/unity-rendering-tutorial/unity-recording-kit/#clock)
- [迁移验收单](https://kkjusdoit.github.io/unity-rendering-tutorial/unity-recording-kit/#verify) · [离线单页源文件](unity-recording-kit/index.html)

## 教材原则

**让新手看得懂，也让有六年开发经验的读者学到能带回项目的东西。**

- 从一次需要判断的真实问题切入。先让读者做选择，再给证据。比如绘制调用减少后，哪些数据会让你暂缓上线？
- 把关键机制讲到代码或调用栈。保留足以复现问题的输入、反例和验证办法，说明哪种测试会漏报。
- 数字要能复核。写明设备、样本、单位和对照条件，区分实测、推算与尚待验证的假设。
- 正文只留理解结论所需的内容。进阶细节按需展开，让读者能改一个变量、看见结果变化，最终知道下次该查哪里。

## 后续新增约定

- 新专题统一放在独立子目录 `<topic-slug>/index.html`（离线自包含、尽量零外部依赖），不覆盖已有专题链接。
- 同步在 `notes.html` 与本 `README.md` 增加条目，推送到 `main` 分支后 GitHub Pages 自动发布。

> 本仓库仅包含学习笔记、简化原理演示与报告文档，不包含完整 Unity 工程源码。
