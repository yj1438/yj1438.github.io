---
title: 同一个 harness，两个 GPT：鹈鹕与黑洞第三季
pubDatetime: 2026-12-15T01:40:00+08:00
description: 题目不变，这次换的是模型：GPT-6.2 Sol 与 GPT-6.3 Astra 在同一个 harness 里做鹈鹕骑车和 H5 黑洞，另有一道 Three.js 的 3D 骑行短片。五份产物可在线试玩；鹈鹕两家都没出错，黑洞的光子环和盘内缘都与史瓦西解对得上。
featured: true
tags:
  - GPT
  - AI Agent
  - 横评
  - Codex
---

前两季我做的是同一件事：固定模型，换 harness。第一季把 GLM-5.3-FLASH 装进三个壳，第二季把 GLM-5.4 装进四个壳，两次的结论都是同一句：同一个模型，装进不同的壳，交出来的作业差别很大。

这次把变量换过来：**壳不动，换模型**。GPT-6.2 Sol 和 GPT-6.3 Astra 做同样的题，看差别在哪。

![前两季固定模型换 harness，这一季固定 harness 换模型](../../assets/images/gpt-s3-overview.svg)

## 1. 实验设置

- **模型**：GPT-6.2 Sol 与 GPT-6.3 Astra
- **harness**：Codex。Sol 的耗时取自 Codex 任务完成事件；Astra 是否在同一个壳里跑、各题用了多久，**待补**
- **提示词**：与前两季相同

题目还是那两道。第一道：

> Generate an SVG of a pelican riding a bicycle
>
> 并且可以动起来

第二道：

> 一个 HTML 页面。使用 web 技术写一个黑洞演示，要 fancy，可以使用 webgl 或 web gpu 等最新技术实现。单页 HTML 即可，fancy 的同时也要尽可能真实，可以添加简单的交互。

Astra 的目录里还多出第三份产物，一个用 Three.js 做的 3D 骑行短片。它的提示词，以及 Sol 有没有拿到这道题，**待补**。

先看总账（耗时为从提交到交付的完整任务时间）：

| | 鹈鹕骑车 | H5 黑洞 | 黑洞代码量 |
| --- | --- | --- | --- |
| GPT-6.2 Sol | 4m48s | 9m11s | 930 行 |
| GPT-6.3 Astra | 待补 | 待补 | 241 行 |

## 2. 第一题：鹈鹕骑车

两份都是原图直接嵌入，会动：

<style>
  .s3-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 14px; margin: 1.5rem 0; }
  .s3-grid figure { margin: 0; display: flex; flex-direction: column; }
  .s3-grid img { width: 100%; border-radius: 6px; display: block; }
  .s3-grid figcaption { text-align: center; font-size: .85rem; opacity: .7; margin-top: .4rem; }
  .s3-grid.contain img { aspect-ratio: 4 / 3; object-fit: contain; background: #f7f4ed; }
  @media (max-width: 640px) { .s3-grid { grid-template-columns: 1fr; } }
</style>

<div class="s3-grid contain">
  <figure>
    <img src="/demos/s3/pelican-sol.svg" alt="GPT-6.2 Sol 生成的鹈鹕骑车动画" loading="lazy" />
    <figcaption>GPT-6.2 Sol · 4m48s</figcaption>
  </figure>
  <figure>
    <img src="/demos/s3/pelican-astra.svg" alt="GPT-6.3 Astra 生成的鹈鹕骑车动画" loading="lazy" />
    <figcaption>GPT-6.3 Astra · 待补</figcaption>
  </figure>
</div>

| | GPT-6.2 Sol | GPT-6.3 Astra |
| --- | --- | --- |
| 体积 | 17.9 KB | 41.5 KB |
| 画面 | 黄昏，纸纹质感，青绿色自行车 | 水手帽，红围巾，红色自行车，海面上有帆船 |
| 动画实现 | 17 处 SMIL | 30 处 SMIL |
| 路面 | 向左滚 | 向左滚，帆船、海浪、路面三层视差 |
| 鹈鹕本体 | 蹬腿、围巾飘、眨眼 | 蹬腿、围巾飘、眨眼，加点头和身体摇摆 |
| 背景 | 完全静止 | 除了云，都在动 |

**这一题两家都没出错。** 上一季四家里有三家有硬伤：路面方向反了、鹈鹕本体不动、背景整层静止。所以这次我一开始就用了上一季的办法，把两份动画定格在多个时刻，逐帧量。

路面方向都对。Sol 的路面在 0.18 秒内左移 46 像素，鹈鹕朝右骑。Astra 的背景分三层，帆船每秒 125 个坐标单位，海浪 250，路面 812，全部向左。

轮子和路面不打滑。Sol 的轮子半径 91，转一圈 2.16 秒，折合每秒 265 个单位；路面每 0.544 秒移动 144，也是每秒 265。Astra 的轮胎外沿半径 155，转一圈 1.2 秒，折合每秒 812 个单位；路面每 1.2 秒移动 974，也是 812。两家都对得很准。

该动的都动了。腿都在蹬，脚都踩在踏板上，曲柄和踏板同步，两家都会眨眼。

差别在背景。Sol 的太阳、云、远山、海面全部静止，我量了三块背景区域，像素差是 0，整张图只有路面在滚。Astra 的云也是静止的，但帆船、海浪、路面以三种速度向左，越近越快，海鸥还在上下起伏。只看 Sol 也会觉得鹈鹕在骑，只是它身后的世界没动。

体量上 Astra 是 Sol 的 2.3 倍，多出来的主要是这些背景和本体的小动作。它的目录里还有一个 600×470 的 GIF，240 帧，9.6 秒。

## 3. 第二题：H5 黑洞

两份都是 WebGL2 的实时光线追踪，零依赖单文件。截图在同一台机器、同一个窗口尺寸下取。

**GPT-6.2 Sol · 9m11s**，页面叫「事件视界」：

![GPT-6.2 Sol 的黑洞：事件视界](../../assets/images/s3-blackhole-sol.jpg)

**GPT-6.3 Astra**，页面叫「UMBRA」：

![GPT-6.3 Astra 的黑洞：UMBRA](../../assets/images/s3-blackhole-astra.jpg)

两家的做法不一样：

| | GPT-6.2 Sol | GPT-6.3 Astra |
| --- | --- | --- |
| 代码量 | 930 行，37.2 KB | 241 行，16.0 KB，写法很密 |
| 光线怎么算 | 每个像素逐步积分，最多 160 步 | 启动时把光线算进一张查找表，每帧只查表 |
| 观察者 | 在 12 到 28 倍史瓦西半径处 | 在无穷远处 |
| 帧率 | 代码里自己限了最多 30 帧 | 每帧都画 |
| 每帧耗时 | 约 2.1 毫秒 | 约 1.3 毫秒 |
| 控件 | 三个视角预设、仰角、距离、吸积盘开关、引力透镜开关、暂停、复位、全屏、模型说明，支持键盘 | 仰角、曝光、时间流速、缩放、暂停、复位、全屏 |

Sol 走的是每个像素老老实实算的路，所以每帧更重，它干脆把帧率限在 30，再配了一个分辨率自动降级的机制。界面做得最全，还有一个「模型说明」弹窗解释引力透镜和多普勒增亮。Astra 换了个思路：史瓦西时空里的光线形状只跟一个参数有关，启动时先算好一张 3072×512 的表，之后每个像素只做几次查表，所以代码更短、每帧更省，还能把更高阶的像画出来。

两家的每个控件我都操作过，画面都有对应变化。Sol 的吸积盘和引力透镜可以分别关掉：关掉透镜，盘变回一个平直的圆盘，中间一个黑球；关掉盘，只剩被弯折的星空。

**物理是对的。** 这一条是这次新加的检查。从正上方看一个史瓦西黑洞，光子环的半径是史瓦西半径的 2.598 倍，这是个定值；吸积盘内缘在 3 倍史瓦西半径处，但光线弯曲会让它看起来往外挪。我按测地线方程数值积分算了这两个位置，再从截图里沿半径量亮度：

<div class="s3-grid">
  <figure>
    <img src="../../assets/images/s3-blackhole-top-sol.jpg" alt="GPT-6.2 Sol 的黑洞，从正上方看" loading="lazy" />
    <figcaption>GPT-6.2 Sol：仰角 88°，距离 12 rₛ</figcaption>
  </figure>
  <figure>
    <img src="../../assets/images/s3-blackhole-top-astra.jpg" alt="GPT-6.3 Astra 的黑洞，从正上方看" loading="lazy" />
    <figcaption>GPT-6.3 Astra：仰角 90°，放大 1.75 倍</figcaption>
  </figure>
</div>

| | 光子环位置 | 盘内缘位置 |
| --- | --- | --- |
| GPT-6.2 Sol | 量到 126 像素，理论 126.2 | 量到 181 像素，理论 181 |
| GPT-6.3 Astra | 量到 256.0 像素，理论 256.0 | 量到 342.5 像素，理论 341.5 |

两家都在 1% 以内。换句话说，画面好看之外，它们算的确实是广义相对论，不是画一圈光装饰上去的。

## 4. 第三题：3D 骑行短片

Astra 的目录里还有一份 588 KB 的单文件，一只戴飞行镜的鹈鹕在海边小镇沿路骑行，Three.js 渲染，附了一段 19 秒的 1080p 预览视频。

![PELAGO：鹈鹕在海边小镇骑行](../../assets/images/s3-pelago.jpg)

<div class="s3-grid">
  <figure>
    <img src="../../assets/images/s3-pelago-bell.jpg" alt="按车铃后鹈鹕转头看向镜头" loading="lazy" />
    <figcaption>按车铃，鹈鹕转过头来</figcaption>
  </figure>
  <figure>
    <img src="../../assets/images/s3-pelago-sunset.jpg" alt="切换到日落光照" loading="lazy" />
    <figcaption>日光与日落切换</figcaption>
  </figure>
  <figure>
    <img src="../../assets/images/s3-pelago-orbit.jpg" alt="拖动后的自由视角" loading="lazy" />
    <figcaption>拖动环视，切到自由视角</figcaption>
  </figure>
  <figure>
    <img src="../../assets/images/s3-pelago-zoom.jpg" alt="滚轮放大" loading="lazy" />
    <figcaption>滚轮放大</figcaption>
  </figure>
</div>

我逐个试过的：四档镜头（电影跟拍、沿岸侧拍、骑手特写、自由视角），拖动环视，滚轮缩放，暂停，隐藏界面，日光与日落切换。按车铃，鹈鹕会转过头来、张开嘴，车铃的敲锤也会摆。全部生效。

它不是模型文件加动画，整个场景是程序生成的：羽毛、喙、车架都是代码里逐片生成的几何体；腿是按踏板位置反算膝盖的两段骨骼；景深、环境光遮蔽和泛光都是自己写的后期。环境音和车铃按源码是用 Web Audio 合成的，这部分我没有试听。源码分九个模块，附构建脚本和说明。

代价是每帧 643 次绘制调用。在我的机器上，按显示器的像素密度渲染 2202×1320，每帧约 4.2 毫秒。

## 5. 怎么看

- **前两题两家打平。** 都没有出错，差别是取向：Sol 的鹈鹕更克制，背景不动；黑洞的界面更完整，但自己限了 30 帧。Astra 的鹈鹕背景更丰富，黑洞更短、每帧更省。
- **这一季多出来的东西在 Astra 那边。** 三层视差的鹈鹕、换成查表算法的黑洞，还有一个 3D 短片。如果第三题 Sol 也拿到了题，那这票我投 Astra；如果这道题只给了 Astra，那它只说明 Astra 多交了一份作业，不构成模型之间的高下。**这一点待补。**
- **耗时这次说不了。** Astra 的耗时没有记录，所以“快慢”和“质量”的关系这一季不下结论。

需要说明我查了什么、没查什么。鹈鹕题两份都定格逐帧量过，结论可以放心。黑洞题我验证了画面在动、每个控件操作后画面有变化，以及光子环和盘内缘的位置；双指缩放和全屏没有测。每帧耗时是我在后台强制同步渲染、等 GPU 画完再计的，量的是一帧要多久，不是屏幕上的实际帧率。3D 短片我没有试听声音，也没有点截图按钮。

两次实验加这一次，有一点一直没变：题目相同，交出来的东西可以差很多。前两次差在壳，这一次差在模型。

**在线试玩**：

- [GPT-6.2 Sol · 黑洞](https://yj1438.github.io/demos/s3/blackhole-sol.html) / [鹈鹕](https://yj1438.github.io/demos/s3/pelican-sol.svg)
- [GPT-6.3 Astra · 黑洞](https://yj1438.github.io/demos/s3/blackhole-astra.html) / [鹈鹕](https://yj1438.github.io/demos/s3/pelican-astra.svg) / [3D 短片](https://yj1438.github.io/demos/s3/pelago-astra.html)（588 KB，需要 WebGL 2）

前两季在这里：[第一季：GLM-5.3-FLASH，三个 harness](/posts/glm-53-flash-three-harnesses/)、[第二季：GLM-5.4，四个 harness](/posts/harness-comparison-season-2/)。
