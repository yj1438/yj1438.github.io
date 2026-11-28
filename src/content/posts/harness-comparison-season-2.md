---
title: GLM-5.4 四个 harness 实测：鹈鹕与黑洞第二季
pubDatetime: 2026-11-28T22:30:00+08:00
description: 同一道鹈鹕骑车与 H5 黑洞题，隔两个月再做一次：模型从 GLM-5.3-FLASH 升到 GLM-5.4，harness 从三个加到四个（新增 DeepSeek Harness）。八份产物全部可在线试玩，并对照第一季看哪些结论还站得住。
featured: true
tags:
  - GLM
  - AI Agent
  - 横评
  - Claude Code
  - ZCode
  - DeepSeek
---

两个月前我做过一次实验：同一个模型装进三个 harness，跑两道题，看壳的差异有多大。这次是第二季——**模型升了，harness 多了一个，题没变**。

![第一季与第二季对照：模型、harness 与题目](../../assets/images/harness-s2-overview.svg)

## 1. 实验设置

- **模型**：GLM-5.4（第一季是 GLM-5.3-FLASH）
- **harness**：ChatGPT 桌面版、Claude Code、ZCode，加上新加入的 DeepSeek Harness（下文简称 dsh）
- **提示词**：与第一季逐字相同
- **计时**：从提交指令到最终交付的完整任务时间，同一台机器
- **截图**：四份黑洞页在同一台机器上同一次打开后截取

两道题还是老样子。第一道：

> Generate an SVG of a pelican riding a bicycle
>
> 并且可以动起来

第二道：

> 一个 HTML 页面。使用 web 技术写一个黑洞演示，要 fancy，可以使用 webgl 或 web gpu 等最新技术实现。单页 HTML 即可，fancy 的同时也要尽可能真实，可以添加简单的交互。

先看总账（耗时为从提交到交付的完整任务时间）：

| harness | 鹈鹕骑车 | H5 黑洞 | 黑洞代码量 |
| --- | --- | --- | --- |
| ChatGPT 桌面版 | 6m01s | 5m38s | 1096 行 |
| DeepSeek Harness | 1m02s | 5m41s | 576 行 |
| ZCode | 10m58s | 17m40s | 1025 行 |
| Claude Code | 23m11s | 40m12s | 876 行 |

最快的和最慢的，鹈鹕题差 22 倍，黑洞题差 7 倍。但耗时和产物质量不是一回事：鹈鹕题里，四家有三家的画面有明显的错，最快的两家和最慢的那家都在里面。

## 2. 第一题：鹈鹕骑车

四只鹈鹕都是原图直接嵌入，会动：

<style>
  .pelican-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 14px; margin: 1.5rem 0; }
  .pelican-grid-item { margin: 0; display: flex; flex-direction: column; }
  .pelican-grid-img { width: 100%; aspect-ratio: 4 / 3; object-fit: contain; border-radius: 6px; background: #f7f4ed; }
  .pelican-grid-cap { text-align: center; font-size: .85rem; opacity: .7; margin-top: .4rem; }
  @media (max-width: 640px) { .pelican-grid { grid-template-columns: 1fr; } }
</style>

<div class="pelican-grid">
  <figure class="pelican-grid-item">
    <img src="/demos/s2/pelican-gpt.svg" alt="ChatGPT 桌面版生成的鹈鹕骑车动画" class="pelican-grid-img" loading="lazy" />
    <figcaption class="pelican-grid-cap">ChatGPT 桌面版 · 6m01s</figcaption>
  </figure>
  <figure class="pelican-grid-item">
    <img src="/demos/s2/pelican-dsh.svg" alt="DeepSeek Harness 生成的鹈鹕骑车动画" class="pelican-grid-img" loading="lazy" />
    <figcaption class="pelican-grid-cap">DeepSeek Harness · 1m02s</figcaption>
  </figure>
  <figure class="pelican-grid-item">
    <img src="/demos/s2/pelican-zai.svg" alt="ZCode 生成的鹈鹕骑车动画" class="pelican-grid-img" loading="lazy" />
    <figcaption class="pelican-grid-cap">ZCode · 10m58s</figcaption>
  </figure>
  <figure class="pelican-grid-item">
    <img src="/demos/s2/pelican-cc.svg" alt="Claude Code 生成的鹈鹕骑车动画" class="pelican-grid-img" loading="lazy" />
    <figcaption class="pelican-grid-cap">Claude Code · 23m11s</figcaption>
  </figure>
</div>

这一题先看四份产物的基本情况：

| | ChatGPT 桌面版 | dsh | ZCode | Claude Code |
| --- | --- | --- | --- | --- |
| 体积 | 11.3 KB | 9.1 KB | 18.4 KB | 33.5 KB |
| 画面 | 干净规范，草地、路面、云和太阳 | 简笔画风，元素最少 | 远山、树木、灌木分层视差滚动，后轮带扬尘 | 鹈鹕戴着飘动的围巾，车筐里有一条在摆动的鱼；还有眨眼、点头、鼓腮这些小动作 |
| 动画实现 | 20 处 SMIL | 17 处 SMIL | 43 处 SMIL | 15 段 CSS `@keyframes`，不用 SMIL |
| 鹈鹕本体在做什么 | 只整体上下颠，腿不蹬 | 腿在蹬，喉囊在晃 | 蹬腿、晃头、围巾飘、喉囊晃、眨眼 | 眨眼、点头、鼓腮，围巾和鱼在动 |
| 背景与路面 | 在滚动 | **在滚动，但方向反了** | 在滚动 | **完全静止** |
| 无障碍标注 | 仅 `aria-label` | 无 | 仅 `<title>` | `<title>` + `<desc>` + `aria-` |

这张表里最后两行，是我第一稿漏掉的。当时我只数了每个文件里有多少处动画，四家都有十几到四十处，就都写了“会动”。实际上有三种错，都是看了实际播放才发现的。

**dsh 的路面方向是反的。** 鹈鹕朝右骑，云和速度线都往左走，唯独路面的白色虚线在往右走。我把动画定格在几个时刻量了虚线位置：0.2 秒内右移 28 个单位，0.4 秒走满一个周期 70。源码里对应的是虚线偏移量从 0 变到 -70，符号写反了。

**ChatGPT 桌面版的鹈鹕本体没有局部动作。** 它有 20 处动画，数量排第二，但逐个数下来：车轮、牙盘、链条、云、路面、速度线、尘土都在动，鹈鹕自己只有整体上下颠 6 个单位。腿、脖子、头、喉囊、翅膀一个动画都没有。结果是牙盘在转，腿却一动不动地伸在上面。

**Claude Code 的整个背景是静止的。** 这一只的画面是四家里最好看的，所以问题最隐蔽：云、远山、近山、树丛、路面五层背景全都铺好了循环用的重复副本，却没有任何一层挂上滚动动画。定格在两个时刻对比，路面虚线的位置一个像素都没变。车在骑，轮子在转，鹈鹕在蹬，但它身后的世界纹丝不动。

三种错对应三种不同的失误：一处符号、一类元素漏了、一整层动画漏了。 耗时最短的 dsh 反而把蹬腿和喉囊都做对了，画面最讲究的 Claude Code 漏了最大的一块。

所以这一题真正要看的不是“动了多少处”，而是“鹈鹕像不像在骑车”。四家里背景和本体都对的只有 ZCode 一家。实现手法上有一个分叉：Claude Code 是唯一用 CSS 关键帧而不是 SMIL 的，dsh 和 ZCode 的腿则是直接改路径的 `d` 属性来蹬。三种做法都能动，差别在写法和能表达的动作上，不在对错。

## 3. 第二题：H5 黑洞

四份都是 WebGL2 片元着色器的实时光线追踪，在我这台机器上全部跑满 120 FPS，全部零依赖单文件。

**ChatGPT 桌面版 · 5m38s**，1096 行，四份里最长。界面是全英文的，左下角一个可折叠的控制台，右下角自报渲染分辨率和积分步数：

![ChatGPT 桌面版的黑洞：SAGITTARIUS A*](../../assets/images/s2-blackhole-gpt.png)

**DeepSeek Harness · 5m41s**，576 行，四份里最短，也是唯一用了不到六分钟就交稿的。功能克制：四个滑杆加一个暂停，左上角写了一段物理说明：

![DeepSeek Harness 的黑洞：SCHWARZSCHILD](../../assets/images/s2-blackhole-dsh.png)

**ZCode · 17m40s**，1025 行。物理选项最多——可以把阴影的临界曲线单独画出来，视角有经典、俯视、近观、远景四档预设，左上角实时显示渲染分辨率和倾角：

![ZCode 的黑洞：Schwarzschild](../../assets/images/s2-blackhole-zai.png)

**Claude Code · 40m12s**，876 行。这一份多做了一个别家都没做的功能：**按真实天体换算尺度**。选人马座 A*，它会算出对应的引力半径、最内稳定圆轨道和轨道周期，标在面板下方：

![Claude Code 的黑洞：BLACK HOLE](../../assets/images/s2-blackhole-cc.png)

四家不约而同都做了色调映射、泛光和双指缩放。泛光和缩放在第一季也已经是三家都有，所以这些不算这一季的新东西，只是又齐了一遍。

**在线试玩**：

- [ChatGPT 桌面版 · 黑洞](https://yj1438.github.io/demos/s2/blackhole-gpt.html) / [鹈鹕](https://yj1438.github.io/demos/s2/pelican-gpt.svg)
- [DeepSeek Harness · 黑洞](https://yj1438.github.io/demos/s2/blackhole-dsh.html) / [鹈鹕](https://yj1438.github.io/demos/s2/pelican-dsh.svg)
- [ZCode · 黑洞](https://yj1438.github.io/demos/s2/blackhole-zai.html) / [鹈鹕](https://yj1438.github.io/demos/s2/pelican-zai.svg)
- [Claude Code · 黑洞](https://yj1438.github.io/demos/s2/blackhole-cc.html) / [鹈鹕](https://yj1438.github.io/demos/s2/pelican-cc.svg)
- [第一季的六份产物](https://yj1438.github.io/demos/)

## 4. 和第一季比

把两季都参加的三个 harness 拉出来对照（黑洞题）：

| harness | 第一季代码量 | 第二季代码量 | 第一季着色器参数 | 第二季着色器参数 |
| --- | --- | --- | --- | --- |
| ChatGPT 桌面版 | 450 行 | 1096 行 | 13 | 26 |
| Claude Code | 515 行 | 876 行 | 23 | 22 |
| ZCode | 703 行 | 1025 行 | 16 | 33 |

（着色器参数按源码中 `uniform` 出现次数计，两季同一口径。）

**代码量整体涨了，但不是每一家、每一项都涨。** 三家的行数都是 1.4 到 2.4 倍；着色器参数 ChatGPT 桌面版和 ZCode 翻倍，Claude Code 基本持平。所以“模型升级了，产物就全面变强”这个说法，在这里要打个折。另外模型升级和 harness 迭代各占多少，我没法拆开——两个变量同时变了。

**但第一季有两条结论，这次站不住了。**

第一条是关于无障碍标注。第一季只有 ZCode 的鹈鹕带了 `aria-labelledby`，我当时把它写成“harness 自己的习惯”。这一季带 `aria-` 标注的是 ChatGPT 桌面版和 Claude Code，ZCode 只有一个 `<title>`。一次观察撑不起“习惯”这个词，那条结论我收回。

第二条是关于“慢工出细活”的方向。第一季 ZCode 最慢，产物细节最多，我把两件事连在了一起。这一季最慢的是 Claude Code，它的鹈鹕细节确实最多，围巾、车筐里的鱼、鼓腮都有；但它的背景整层是静止的。所以“多花时间”换来的是细节更密，不是错误更少。这一条我也收回：耗时长的产物更好看，不等于更对。

还有一条是这一季才看清楚的。第一季我是看着静态截图写的结论，这一季初稿也是——先数了每个文件里有多少处动画，然后写“四家都会动”。实际上有三家的画面有明显问题，全是逐帧对比才看出来的。数标签个数不等于看过成品，这个教训比这一季的排名更要紧。

## 5. 怎么选

这一季我在 Claude Code 和 ZCode 之间选，但两家的短板都得先说清楚：

- **ZCode**：这一轮我没有在它身上发现明显错误。鹈鹕题是四家里唯一背景和本体都对的；黑洞题物理选项最全，临界曲线可以单独开关，打开后那圈线贴着阴影边缘，说明渲染结果和解析公式对得上。代价是黑洞题十七分钟。
- **Claude Code**：上限最高，也最不稳。鹈鹕是四家里最好看的一只，黑洞多做了一个按真实天体换算尺度的功能，三档数值我核过，都算对了。但鹈鹕的背景整层静止，一个最显眼的错。它还是最慢的，黑洞题四十分钟。

另外两家，这一季我不推荐：ChatGPT 桌面版的鹈鹕本体只有整体上下颠，dsh 的路面方向反了。它们的黑洞我逐个操作了滑杆和开关，都正常，想要一个能跑的黑洞演示，两家都在六分钟左右交稿。

至于我自己的偏好：这一季我投 ZCode，因为它是唯一两道题都没出错的。上一季我也投了 ZCode，但那一季的理由（无障碍标注、慢工出细活）这一季都没能复现，所以这票投给的是“这一轮我在它身上没找到错”，不是对某个 harness 的长期信任。

需要说明的是我查了什么、没查什么。鹈鹕题四份我都定格在多个时刻逐帧比对过，结论可以放心。黑洞题我只验证了画面在动、每个滑杆和开关操作后画面有变化，以及 ZCode 的临界曲线和 Claude Code 的天体换算这两处算得对；拖拽、缩放、视角预设这些交互没有逐项测，所以“黑洞没发现问题”的范围到此为止。

两次实验能确定的东西其实不多，能确定的是这一句：**同一个模型，装进不同的壳，交出来的作业差别很大**。这一点两季都没有变。

第一季在这里：[GLM-5.3-FLASH 最佳 agent？—— 同一模型，三个 harness 的实测](/posts/glm-53-flash-three-harnesses/)。
