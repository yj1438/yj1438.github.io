---
title: B站视频的下载和合成
pubDatetime: 2026-11-15T00:00:00+08:00
description: PC 端用 yt-dlp 下载 B 站在线视频（cookies、格式选择与分 P 的坑），移动端客户端离线缓存的 m4s 无损合成为 MP4。两条路径都整理成了开源 skill。
tags:
  - yt-dlp
  - B站
  - ffmpeg
  - 踩坑
---

想把 B 站视频带回家，无非两种情况：**在 PC 上看到想存的在线视频**，以及**在移动端客户端里下载过、却只有客户端能播的离线缓存**。这两件事我分别折腾了一阵，把经验整理成了一个开源 skill——[bilibili-video](https://github.com/yj1438/skills)，本文讲两条路径的做法和坑。

## 1. 下载在线视频：yt-dlp

工具选 [yt-dlp](https://github.com/yt-dlp/yt-dlp)，ffmpeg 装好（音视频流分离下载、自动合并）。命令本身不复杂，复杂的是**登录态**。

### cookies：三条实测认知

**`--cookies-from-browser chrome/edge` 已经死了。** Chrome 127 起浏览器对 cookie 引入 app-bound 加密，yt-dlp 解不出内容，必然报 `Failed to decrypt with DPAPI`——这是浏览器的设计（yt-dlp [#10927](https://github.com/yt-dlp/yt-dlp/issues/10927)），无解，别在这条路上浪费尝试。

**两条活路。** 一是手动导出 Netscape 格式的 cookies.txt：浏览器登录 B 站 → F12 → Network 里任选一个 `api.bilibili.com` 请求 → 把整条 `Cookie:` 头逐行整理成 cookies 文件（`SESSDATA` 和 `bili_jct` 必须在）。二是浏览器自动化导出——让 agent 附加本机已登录的浏览器会话直接取 cookie，我的 skill 里就是这么干的。完整步骤都写在 skill 里，这里不展开。

**「能用」不等于「权益最新」。** 这是我 11 月实测踩的坑：一份旧 cookies 文件下载完全正常，但档位被压到了 480P——文件是当年非会员态导出的，登录态有效，会员权益早就没了。所以探底 (`-F`) 结果远低于账号应有水平时，**第一动作是重新导出 cookies，而不是断定画质不存在**。

登录态决定清晰度上限：无登录封顶 1080P30（H.264）；cookies 解锁 1080P60 / 4K60 / 杜比视界 / FLAC Hi-Res。会员画质还需要账号本身有权限。

### 探底与格式选择

下载前先 `-F` 看一遍所有格式（4K/HDR 片源单文件可达数百 MB）：

```bash
yt-dlp --cookies cookies.txt -F "URL"
# 按格式 ID 下载（最佳视频轨 + 最佳音轨）
yt-dlp --cookies cookies.txt -f "<视频ID>+<音频ID>" -o "%(title)s [%(id)s].%(ext)s" "URL"
# 懒人版：默认最优组合
yt-dlp --cookies cookies.txt -f "bv*+ba/b" "URL"
```

同分辨率常有三种编码可选，特性不同：

| 编码 | 特点 |
| --- | --- |
| `avc1`（H.264） | 兼容性最好，无登录档即此编码 |
| `hvc1`（HEVC） | 体积最小，杜比视界只有 HEVC 轨 |
| `av01`（AV1） | 压缩效率居中，同码率观感不差 |

注意懒人版 `bv*` 在同分辨率多编码时**默认选 AV1**（压缩效率优先，码率偏低但观感同级）；要码率最高的 AVC/HEVC 版本，得按 `-F` 表显式指定格式 ID。

### 分 P 与静默失败

多分 P 视频直接下会抓全部分 P，文件名自动带 `pNN` 标题；只要某一 P 就用 `URL?p=N`。真正要小心的是：**大文件下载可能静默失败**——命令没有报错输出，但什么都没下完。我那次 4 个分 P 里挂了 2 个，全是网络抖动，残片形如 `.fXXXXX.mp4` / `.m4a`。判断方法很朴素：**没有输出就是失败**，删掉残片对失败的分 P 单独重跑。

## 2. 合成移动端缓存：把 m4s 变回 MP4

B 站客户端的离线缓存是分离的流文件，只有客户端自己能播。目录长这样：

```
<缓存目录>/
  <作者ID>/
    entry.json        ← 元信息（标题、作者、BV 号）
    <cid>/
      index.json
      video.m4s       ← 视频流
      audio.m4s       ← 音频流
```

合成很简单：找到同一目录下的两个 m4s，`-codec copy` 直接封装——**不重编码，无损且极快**，文件名从 `entry.json` 取 `[作者]标题.mp4`。我把它做成了脚本（[restore.js](https://github.com/yj1438/skills/blob/main/plugins/bilibili-video/scripts/restore.js)），支持整目录递归扫描：

```bash
# 递归扫描整个缓存目录，合并产物归集到指定目录
node restore.js "<缓存目录>" --output "<视频库目录>" --index
```

`--index` 会顺手生成一份清单（文件名、作者、标题、大小、BV 号），方便以后知道库里有什么。新旧两代缓存结构都兼容（新一代的 `entry.json` 在 `c_<cid>/` 里面一层）。同名文件自动追加序号，不会覆盖。

一个要知道的边界：**合并产物只含音视频轨**——弹幕（`danmaku.xml`）和封面（`cover.jpg`）不会进 MP4。删除客户端缓存前，如果这两样在意，要单独导出。

## 收尾

两条路径都整理进了开源 skill [bilibili-video](https://github.com/yj1438/skills)（它就是[双端插件市场](/posts/dual-marketplace-agent-skills/)里那个 bilibili-restore 的进化版，v1.2.0 还加了入库登记脚本），装上之后对 agent 说「下载这个 BV 号」或「还原 B 站缓存」就能干活：

```
/plugin marketplace add yj1438/skills
/plugin install bilibili-video@yj-skills
```

一个提醒：cookies 是登录凭证，**勿外传、勿提交进仓库**，不用时删掉；万一泄露，B 站改密码即失效。
