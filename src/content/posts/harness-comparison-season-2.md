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
| DeepSeek Harness | 1m12s | 5m41s | 576 行 |
| ZCode | 10m58s | 17m40s | 1025 行 |
| Claude Code | 23m11s | 40m12s | 876 行 |

最快的和最慢的，鹈鹕题差 19 倍，黑洞题差 7 倍。数字先放着，看完产物再回头读。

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
    <figcaption class="pelican-grid-cap">DeepSeek Harness · 1m12s</figcaption>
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

这一题的四份产物，基本就是四份耗时数字的具象化：

| | ChatGPT 桌面版 | DeepSeek Harness | ZCode | Claude Code |
| --- | --- | --- | --- | --- |
| 体积 | 11.3 KB | 9.1 KB | 18.4 KB | 33.5 KB |
| 画面 | 干净规范，草地、路面、云和太阳 | 简笔画风，元素最少 | 远处多了树和山丘，路面有黄色分隔线 | 围巾、车筐里装着鱼、挡泥板、挡车轮上的反光片，草地上有小花 |
| 动画手法 | 20 处 SMIL | 17 处 SMIL | 43 处 SMIL | 15 段 CSS `@keyframes`，不用 SMIL |
| 无障碍标注 | 仅 `aria-label` | 无 | 仅 `<title>` | `<title>` + `<desc>` + `aria-` |

一分多钟交出来的那只确实朴素，但它是能动的、结构正确的鹈鹕骑车。花二十多分钟的那只，多出来的全是细节。

有一个技术上的分叉值得一提：Claude Code 是唯一用 CSS 关键帧而不是 SMIL 做动画的。两种都能动。ZCode 的 43 处里有 3 处是路径形变（直接改 `d` 属性），这种逐帧改轮廓的手法用 CSS 关键帧不好表达；CSS 的优势则是写法直观、和样式放在一起。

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

第二条是关于“慢工出细活”的方向。第一季 ZCode 最慢，产物细节最多，我把两件事连在了一起。这一季最慢的是 Claude Code，而它的鹈鹕确实是细节最多的那只——方向对上了，但主角换了。所以更准确的说法是：**在愿意多花时间的 harness 里，多出来的时间倾向变成细节**，而不是某个具体的 harness 慢。

## 5. 怎么选

如果这一季只能留一个，我在 Claude Code 和 ZCode 之间选，**取决于你要什么**：

- **要一件拿得出手的成品**：Claude Code。鹈鹕的细节密度、黑洞的天体尺度换算，都是另外三家没想到去做的。代价是最慢，黑洞题四十分钟。
- **要在可控时间里拿到可调、可解释的东西**：ZCode。十七分钟，物理选项最全，临界曲线可以单独开关，适合拿来做演示或者讲解。
- **只要一个能用的版本**：ChatGPT 桌面版和 DeepSeek Harness 都在六分钟内交稿，产物完整、没有硬伤。

至于我自己的偏好：这一季两道题的产物，我更常打开的是 Claude Code 那两份。但上一季我投的是 ZCode，这一季就换了人——两次样本，两次不同的答案。所以这个“偏好”的置信度，你自己称一称。

两次实验能确定的东西其实不多，能确定的是这一句：**同一个模型，装进不同的壳，交出来的作业差别很大**。这一点两季都没有变。

第一季在这里：[GLM-5.3-FLASH 最佳 agent？—— 同一模型，三个 harness 的实测](/posts/glm-53-flash-three-harnesses/)。
