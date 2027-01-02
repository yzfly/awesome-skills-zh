# Awesome Claude Skills ZH [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com) [![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg?style=flat-square)](LICENSE)

> 🇨🇳 **中文**：精选 Claude Skills、Agent Skills、LLM Skills 及 AI 智能体开发资源列表。  
> 🇺🇸 **English**: A curated list of awesome Claude Skills, Agent Skills, and AI resources.

---

<div align="center">

**维护者 (Maintainer)**: [云中江树 (yzfly)](https://github.com/yzfly)  
**微信公众号**: 云中江树

<p align="center">
  <a href="#-设计类-skills-专题-design-skills-showcase">🎨 设计专题</a> •
  <a href="#-教育与学习-skills-专题-education--learning">🎓 教育专题</a> •
  <a href="#-背景与核心概念-background--concepts">背景概念</a> •
  <a href="#agent-skill-开放标准-open-standard">开放标准</a> •
  <a href="#-官方文档-official-documentation">官方文档</a> •
  <a href="#-开源-skills-库-open-source-skills">开源库</a> •
  <a href="#-明星单项-skills-featured-standalone-skills">明星 Skills</a> •
  <a href="#-安全与逆向-security--reverse-engineering">安全逆向</a> •
  <a href="#-女娲--人物思维-skill-生态-nuwa--persona-skills">女娲生态</a> •
  <a href="#-中文社区-skills-chinese-community">中文社区</a> •
  <a href="#️-工具与基础设施-tools--infrastructure">工具设施</a> •
  <a href="#-深度文章-articles">深度文章</a>
</p>

</div>

---

## 📖 目录 (Table of Contents)

- [🎨 设计类 Skills 专题 (Design Skills Showcase)](#-设计类-skills-专题-design-skills-showcase) **NEW**
- [🎓 教育与学习 Skills 专题 (Education & Learning)](#-教育与学习-skills-专题-education--learning) **NEW**
- [背景与核心概念 (Background & Concepts)](#-背景与核心概念-background--concepts)
  - [什么是 Agent Skills？](#什么是-agent-skills)
  - [核心价值：上下文效率](#核心价值上下文效率-context-efficiency)
  - [架构演进：代码优先](#架构演进代码优先-code-first)
- [Agent Skill 开放标准 (Open Standard)](#agent-skill-开放标准-open-standard)
- [官方文档 (Official Documentation)](#-官方文档-official-documentation)
- [开源 Skills 库 (Open Source Skills)](#-开源-skills-库-open-source-skills)
- [明星单项 Skills (Featured Standalone Skills)](#-明星单项-skills-featured-standalone-skills)
- [安全与逆向 (Security & Reverse Engineering)](#-安全与逆向-security--reverse-engineering)
- [女娲 · 人物思维 Skill 生态 (Nuwa / Persona Skills)](#-女娲--人物思维-skill-生态-nuwa--persona-skills)
- [中文社区 Skills (Chinese Community)](#-中文社区-skills-chinese-community)
- [工具与基础设施 (Tools & Infrastructure)](#️-工具与基础设施-tools--infrastructure)
- [精选资源集合 (Awesome Collections)](#-精选资源集合-awesome-collections)
- [深度文章 (Articles)](#-深度文章-articles)
- [关于作者 (About)](#-关于作者-about)
- [Star History](#star-history)

---

## 🎨 设计类 Skills 专题 (Design Skills Showcase)

> **一句话安装，照片变海报。** 这批 Skill 都是「现成的工作流」：从一句话、一张废片到一张可以直接发的纸刊 / 海报 / IP 形象，中间只差一个 Skill。它们遵循 [Agent Skills 开放标准](#agent-skill-开放标准-open-standard)，多数原生为 Codex 编写，同样可以放进 Claude Code（`~/.claude/skills/`）、Cursor、豆包、WorkBuddy 等支持 Skill 的 Agent；出图质量取决于宿主可用的图像模型（GPT Image 2 / Nano Banana Pro 等）。
>
> **通用安装**：`npx skills@latest add <owner>/<repo>`，或直接 `git clone` 到技能目录（Codex：`~/.codex/skills/`，Claude Code：`~/.claude/skills/`），重启 Agent 后上传照片、用 `$skill-name` 调用。

> **排序**：按 GitHub Star 从高到低（2026-09-10 抓取）。每条标题后标注所属类别：📰 纸刊·编辑海报（照片或一句话 → 极简纸感版面）/ 🖨️ 风格转译（照片 → 插画 / 印刷 / 复古媒介 / 动画）/ 🧩 品牌·图标·网页。

<p align="center">
  <img src="docs/images/design/hallmark.jpg" width="420" alt="Hallmark 拒绝 AI 味的网页设计 示例">
</p>

<sub>**1 · Hallmark 拒绝 AI 味的网页设计** · 🧩 品牌·图标·网页<br>[**Nutlope/hallmark**](https://github.com/Nutlope/hallmark) ![GitHub Repo stars](https://badgen.net/github/stars/Nutlope/hallmark)<br>Together AI 出品，面向 Claude Code / Cursor / Codex 的「反 AI Slop」设计 Skill。AI 生成的网页太雷同——千篇一律的配色、套路化的排版；Hallmark 先分析简报类型与品牌调性，为它挑一种宏观结构，再从 21 套主题中选最匹配的一套（无匹配时切到 Custom 从零设计），然后跑 57 项反套路检查 + 出稿前自我批评，从色彩搭配、字体层次、留白节奏到微交互逐一把关。四个动词：默认生成、`audit` 给现有页面打分、`redesign` 保留文案与 IA 重做、`study` 从截图 / URL 提取设计 DNA。<br>**适合**：落地页、产品站、作品集等任何不想一眼被认出「AI 做的」的页面。<br>**调用 / 安装**：`npx skills add nutlope/hallmark`</sub>

<p align="center">
  <img src="docs/images/design/gc-minimal-zine-poster.jpg" width="420" alt="极简 zine 海报 示例">
</p>

<sub>**2 · 极简 zine 海报** · 📰 纸刊·编辑海报<br>[**LiamGvchi/gc-minimal-zine-poster**](https://github.com/LiamGvchi/gc-minimal-zine-poster) ![GitHub Repo stars](https://badgen.net/github/stars/LiamGvchi/gc-minimal-zine-poster)<br>大留白纸刊，把一句话做成情绪海报。给它任意主题、句子、物件、情绪、文章构想或照片，产出一张安静的竖版 zine 海报：3:5 仿旧纸张画布、70%–90% 留白、一个小型可清楚表现的主体、衬线 / 打字机 / 等宽字体、一处高饱和色彩锚点，加复印、孔版、网点、凸版或扫描纸张的瑕疵质感。刻意避开广告式布局、光亮样机、电影感布光、3D、霓虹与大段整齐文字。自带 prompt-compiler 与 quality-gate 质检流程，支持生成、参考分析、仅出 prompt、照片输入四种模式。<br>**适合**：公众号封面、App 故事头图、读书日记一页、情绪短句与小景。<br>**调用 / 安装**：`$gc-minimal-zine-poster-v0-3`，clone 到 `~/.codex/skills/gc-minimal-zine-poster-v0-3`；国内可用转存镜像 [yub369302-cyber/gc-minimal-zine-poster](https://github.com/yub369302-cyber/gc-minimal-zine-poster)</sub>

<p align="center">
  <img src="docs/images/design/photo-abstract-editorial.jpg" width="420" alt="摄影抽象编辑 Photo Abstract Editorial 示例">
</p>

<sub>**3 · 摄影抽象编辑 Photo Abstract Editorial** · 📰 纸刊·编辑海报<br>[**ZzzLc0405/photo-abstract-editorial**](https://github.com/ZzzLc0405/photo-abstract-editorial) ![GitHub Repo stars](https://badgen.net/github/stars/ZzzLc0405/photo-abstract-editorial)<br>「原始摄影区域 + 抽象记忆面板 + 诗意英文标题」的竖向编辑杂志风，高级感拉满。原图保留在成品上方或主要区域，下方是由原图空间关系、构图节奏和色彩关系推导出的象牙白极简抽象面板（无纸纹、颗粒或渐变），每个色块、弧线、短条都能追溯到照片本身；成品只保留一个原创英文标题（可选副标题）。8 月初开源几天冲到数千 star。附中英双语完整 prompt，可脱离 Skill 直接当提示词用。<br>**适合**：小红书高级感封面、日常随手拍 → 艺术海报；建筑、风景、人群、旅行照。<br>**调用 / 安装**：复制 `photo-abstract-editorial` 到 `~/.codex/skills/`<br>**注意**：CC BY-NC-SA 4.0，非商用。</sub>

<p align="center">
  <img src="docs/images/design/ip-as-logo.jpg" width="420" alt="IP as Logo 极简圆润 IP 形象生成器 示例">
</p>

<sub>**4 · IP as Logo 极简圆润 IP 形象生成器** · 🧩 品牌·图标·网页<br>[**s1dashu/ip-as-logo-skill**](https://github.com/s1dashu/ip-as-logo-skill) ![GitHub Repo stars](https://badgen.net/github/stars/s1dashu/ip-as-logo-skill)<br>装进 Agent 的品牌形象设计技能。一句「给我的产品设计一个简单的鬼魂 IP 角色，深海军蓝实色背景」丢给 Codex / 豆包 / WorkBuddy，它先给出三个设计方向，确认后一次产出六个独立候选（三个左下、三个右下出场），每个都是 4–7 个基础形状拼成的圆润轮廓、三色（两色 IP + 一色实底）、可直接商用的方形成品。配套免费素材站 [ipaslogo.com](https://ipaslogo.com)。<br>**适合**：产品 / App / 公众号吉祥物、品牌 IP 起稿。<br>**调用 / 安装**：`npx skills@latest add s1dashu/ip-as-logo-skill`</sub>

<p align="center">
  <img src="docs/images/design/gathered-scenes-zine.jpg" width="420" alt="拾景纸刊 Gathered Scenes Zine 示例">
</p>

<sub>**5 · 拾景纸刊 Gathered Scenes Zine** · 📰 纸刊·编辑海报<br>[**Zeejay0/gathered-scenes-zine-skill**](https://github.com/Zeejay0/gathered-scenes-zine-skill) ![GitHub Repo stars](https://badgen.net/github/stars/Zeejay0/gathered-scenes-zine-skill)<br>一个仓库两个子 Skill：**01 实景拼贴** `$scenes-gathered-zine-v1-3` 保留照片中不可替代的现场关系，以真实摄影为锚点，让源自原图的抽象形状、单一高纯度色彩与手撕纤维纸边向纸面延伸（「保留人物与海岸线的关系，文字用中文」）；**02 影像蒸馏** `$scene-distillation-zine-v1-3` 不在成品中保留原照片，从中提取语义核心、情绪张力和视觉隐喻，用纸张、插画、色彩与自由文字重做一件新作品（「不要保留照片本身，让作品表达 XX 主题」）。同仓库还藏着第三个 Skill **莫兰迪电影海报** `$morandi-cinematic-poster-zeejay`：完全保留原照片，靠电影标题排版、五级字号层级、低饱和莫兰迪色调与文字对人物的 1–3 处有意遮挡，把普通照片变成电影海报，最适合人像与旅行照。能把复杂细节压缩成几块大形状，案例按「原始照片 → 观察记录 → 最终作品」归档。实景拼贴进阶玩法见下方选型指南。<br>**适合**：旅行照 → 品牌纸刊、用户投稿再创作；主体关系越清楚效果越好，建议竖图。<br>**调用 / 安装**：三个调用名见上；clone 到 `~/.codex/skills/`<br>**注意**：非商用许可。</sub>

<p align="center">
  <img src="docs/images/design/mono-color.jpg" width="420" alt="单色编辑印刷 Mono-color Editorial Print 示例">
</p>

<sub>**6 · 单色编辑印刷 Mono-color Editorial Print** · 📰 纸刊·编辑海报<br>[**yanliudesign/mono-color-skill**](https://github.com/yanliudesign/mono-color-skill) ![GitHub Repo stars](https://badgen.net/github/stars/yanliudesign/mono-color-skill)<br>不是把图片变单色，而是把一整套「Mono-color + Editorial + Retro Print」视觉规则封装进 Skill：默认一种油墨色，必要时用克制的双色套印（主色版 70%–85%、辅色版 15%–30%，辅色必须有明确任务），25%–55% 可见留白的非对称编辑网格，强 Typography（衬线 / grotesk / 窄体 / 旋转 / 文字即物件），照片转成 Halftone 网点、Riso 颗粒、蓝晒或复印破碎，加轻微套印偏移。8 种单色油墨 + 9 组双色配方写成 `design-system/*.json` 机器可读目录，附 evals 与 GitHub Actions 校验；输出图 + 可复现的生产 prompt + 一份配方。风格高度统一，不会每次随机换一种画面。<br>**适合**：活动海报、公众号配图、小红书封面、X 配图、播客 / 音乐封面、杂志头图、包装贴纸、个人照片再创作。<br>**调用 / 安装**：`git clone https://github.com/yanliudesign/mono-color-skill.git ~/.claude/skills/mono-color`，然后「用 mono-color 帮我做一张关于城市骑行的海报」或上传照片让它重排成单色印刷风<br>**注意**：代码 MIT，示例图 © Yan Liu 另行授权。</sub>

<p align="center">
  <img src="docs/images/design/story-to-handdrawn-video.jpg" width="420" alt="故事 → 手绘日记漫画视频 Story to Handdrawn Video 示例">
</p>

<sub>**7 · 故事 → 手绘日记漫画视频 Story to Handdrawn Video** · 🖨️ 风格转译<br>[**gnipbao/story-to-handdrawn-video**](https://github.com/gnipbao/story-to-handdrawn-video) ![GitHub Repo stars](https://badgen.net/github/stars/gnipbao/story-to-handdrawn-video)<br>开源渲染器（Remotion）+ Agent Skill：输入中文故事文案（Agent 负责分句、分镜、素材生成）或一组已画好的图片（按顺序保留），输出一支 3:4 竖屏手绘故事动画。每个分镜按 layer 配置揭示：文字先擦显，随后黑白画稿、局部细节、彩色插画从左到右分段出现。默认彩铅日记漫画，内置 20 种手绘风格家族；正式渲染 1080×1440，预览 720×960，输出 H.264 静音画面轨，配音与 BGM 自己后期。依赖 Node.js 20+、Python 3.10+、FFmpeg、Chrome。<br>**适合**：中文叙事短视频的「画面底片生产线」，日记漫画、绘本讲解。<br>**调用 / 安装**：clone 仓库跑起渲染器，再把 `skill-package/` 装进 Codex / Claude Code</sub>

<p align="center">
  <img src="docs/images/design/travel-photo-abstraction.jpg" width="420" alt="旅行照片抽象 Travel Photo Abstraction 示例">
</p>

<sub>**8 · 旅行照片抽象 Travel Photo Abstraction** · 📰 纸刊·编辑海报<br>[**Evianis/travel-photo-abstraction**](https://github.com/Evianis/travel-photo-abstraction) ![GitHub Repo stars](https://badgen.net/github/stars/Evianis/travel-photo-abstraction)<br>把旅行 / 日常照片当作一个视觉系统来分析：先盘点可观察的视觉证据（形状、数量、位置、比例、色彩、方向、深度、空间节奏），再把每条保留下来的事实映射为一个极简抽象记号，保留不对称、遮挡、数量组与负空间。生成干净抽象面板后，用 fail-closed 的合成器把未经改动的原照片像素级校验拼回成品。内置 19 张结构参考，按题材自动挑 2–4 张。<br>**适合**：元素丰富、关系清楚的城市、街道、风景照；做一套风格统一的旅拍手账作品集。<br>**调用 / 安装**：clone 后复制 `travel-photo-abstraction` 到 Codex skills 目录，需 Pillow<br>**注意**：Source-available 许可：仅允许原样使用。</sub>

<p align="center">
  <img src="docs/images/design/photo-revival.jpg" width="420" alt="废片焕新 Photo Revival 示例">
</p>

<sub>**9 · 废片焕新 Photo Revival** · 📰 纸刊·编辑海报<br>[**dacnay816y62-hub/photo-revival**](https://github.com/dacnay816y62-hub/photo-revival) ![GitHub Repo stars](https://badgen.net/github/stars/dacnay816y62-hub/photo-revival)<br>普通照片重画成白纸上的手绘诗：3:4 竖构图、80%–88% 留白，主体插画只占整页 10%–16%，铅笔线稿、水彩晕染、干刷边缘、轻微印刷颗粒加一句很小的中文批注。先识别照片里 1–3 个记忆点再重绘，不是滤镜。「把照片重新画成一页诗，而不是把照片修成插画。」<br>**适合**：日常碎片 → 温柔小画，猫 / 食物 / 旧店随手拍都能用，建议 3:4 或 3:5 竖图。<br>**调用 / 安装**：`$photo-revival`</sub>

<p align="center">
  <img src="docs/images/design/concept-sticker-card.jpg" width="420" alt="旅行手帐贴纸卡 Travel Memory Sticker Card 示例">
</p>

<sub>**10 · 旅行手帐贴纸卡 Travel Memory Sticker Card** · 📰 纸刊·编辑海报<br>[**carolinaaafy/travel-memory-sticker-card**](https://github.com/carolinaaafy/travel-memory-sticker-card) ![GitHub Repo stars](https://badgen.net/github/stars/carolinaaafy/travel-memory-sticker-card)<br>把照片转换为一张旅行手帐收藏记忆卡：大幅沉静编辑风插画占据主体，六枚手账贴纸式图案元素自然融入画面，左下角三个关键词。姊妹版 [**travel-memory-card-duo**](https://github.com/carolinaaafy/travel-memory-card-duo) 一次输出两张匹配的图：3:2 横版完整记忆卡 + 只含同六枚贴纸、带真实 Alpha 通道的独立透明 PNG，可直接二次排版或打印贴纸。<br>**适合**：旅行照 → 数字手账（配合 GoodNotes）、贴纸打印。<br>**调用 / 安装**：对任意 Agent（WorkBuddy、飞书豆包、Codex、DeepSeek Harness）说「旅行贴纸：<仓库地址> 安装这个 Skill，然后我会发给你图让你生图」<br>**注意**：仅限个人非商用，禁止再分发。</sub>

<p align="center">
  <img src="docs/images/design/tait-crt-interface.jpg" width="420" alt="CRT 复古界面 TaiT CRT Interface 示例">
</p>

<sub>**11 · CRT 复古界面 TaiT CRT Interface** · 🖨️ 风格转译<br>[**TaiT-tt/tait-crt-interface-skill**](https://github.com/TaiT-tt/tait-crt-interface-skill) ![GitHub Repo stars](https://badgen.net/github/stars/TaiT-tt/tait-crt-interface-skill)<br>把人像、照片或文字描述设计成一张带早期 CRT 计算机界面质感的复古像素风插画：一个占主要面积的像素风主体作为系统壁纸，3–6 个悬浮视窗 + 1–3 个五官 / 饰品局部提取视窗，早期 Macintosh / Minitel / 8-bit 界面语言，棋盘格灰度、硬边锯齿、扫描线、辉光、噪点与固定的 CRT 桶形畸变。内置三种风格模板：街头怪诞、巨像符号、冷面几何，多套预设色卡或按上传图自动配 2–5 色。<br>**适合**：人像头像、乐队 / 活动海报、赛博怀旧封面。<br>**调用 / 安装**：`tait-crt-interface-skill`，可让 Codex 直接从 GitHub 链接安装</sub>

<p align="center">
  <img src="docs/images/design/photo-relic-editorial.jpg" width="420" alt="纸上留影 Photo Relic Editorial 示例">
</p>

<sub>**12 · 纸上留影 Photo Relic Editorial** · 📰 纸刊·编辑海报<br>[**wnby/photo-relic-editorial**](https://github.com/wnby/photo-relic-editorial) ![GitHub Repo stars](https://badgen.net/github/stars/wnby/photo-relic-editorial)<br>竖版编辑图：上半保留真实照片，下半生成克制、可识别、带纸张质感的版画「记忆标本」，从原图提取结构、光线、颜色与重心，几笔淡墨勾出形状，底部一小行配文。自带「纸上北京」系列（天坛、鸟巢、角楼、中国尊……）与四字中文标题范式。可控性高，基本指哪打哪。<br>**适合**：城市地标 / 旅行建筑摄影的编辑化包装，建筑、天际线、水面、道路。<br>**调用 / 安装**：`$photo-relic-editorial`</sub>

<p align="center">
  <img src="docs/images/design/ip-illustration-for-yourself.jpg" width="420" alt="萌粒风个人 IP 全套 IP Illustration for Yourself 示例">
</p>

<sub>**13 · 萌粒风个人 IP 全套 IP Illustration for Yourself** · 🧩 品牌·图标·网页<br>[**EverettFish/ip_illustration_for_yourself**](https://github.com/EverettFish/ip_illustration_for_yourself) ![GitHub Repo stars](https://badgen.net/github/stars/EverettFish/ip_illustration_for_yourself)<br>从一张照片 / 宠物 / 原创角色出发，先确认一个稳定的「萌粒风」角色锚点（稚拙抖动的钢笔线、Q 版豆子比例、干净色块、正常饱和），再从同一锚点生成一整套身份稳定的个人 IP 资产：角色三视图、5 张文章配图小插画、3:4 信息图、与探店 / 旅行实拍融合的成品、Life / Work / Media 三张异形贴纸页、4 个透明文件夹图标、5 张节令信纸、4 张拍立得边框、4 个场景头像、表情包与「表情包夺舍」。同一个发型、同一张脸，在不同用途里仍然是「你」。<br>**适合**：个人品牌 / 公众号作者 / 独立开发者做一套长期复用的 IP 视觉。<br>**调用 / 安装**：clone 到 skills 目录后上传参考图，先确认锚点再批量生成</sub>

<p align="center">
  <img src="docs/images/design/photo-to-zine-postcard.jpg" width="420" alt="照片变 Zine 明信片 Photo to Zine Postcard 示例">
</p>

<sub>**14 · 照片变 Zine 明信片 Photo to Zine Postcard** · 📰 纸刊·编辑海报<br>[**Whiplashzeb/photo-to-zine-postcard**](https://github.com/Whiplashzeb/photo-to-zine-postcard) ![GitHub Repo stars](https://badgen.net/github/stars/Whiplashzeb/photo-to-zine-postcard)<br>把照片转换成一套极简、留白充足、带手绘二创元素的 zine 风明信片。**正面**：上方完整嵌入原图并保持比例，下方大量留白 + 一个来源明确的手绘主元素（水彩 / 水粉 / 墨线 / 拼贴）+ 极简元数据 + 3 个取自原图的色块；**背面**：统一可书写的明信片布局，含邮票区、分割线、地址线和留言区。默认竖版 2:3、100×150 mm、暖白纸底，9 个官方案例。为 Fork 二创而设计，附定制文档。<br>**适合**：个人摄影作品做成可打印的明信片系统、旅行照回礼。<br>**调用 / 安装**：把 `SKILL.md` 和照片一起交给 ChatGPT / Codex</sub>

<p align="center">
  <img src="docs/images/design/pixel-style-poster.jpg" width="420" alt="点阵印刷海报 示例">
</p>

<sub>**15 · 点阵印刷海报** · 🖨️ 风格转译<br>[**v92388375-gif/pixel-style-poster-skill**](https://github.com/v92388375-gif/pixel-style-poster-skill) ![GitHub Repo stars](https://badgen.net/github/stars/v92388375-gif/pixel-style-poster-skill)<br>精细点阵 bitmap 印刷风，**不是复古游戏像素**：用细密的小点表现明暗，像老式激光打印机把图像印在带纤维纹理的米白纸上，加轻微扫描线、油墨渗透、套色偏移和纸张颗粒；主体贴字排版、周围小注释、克制配色系统。默认 3:4 竖版。很挑原图，高饱和、复杂纹理、人脸细节处理都好。<br>**适合**：植物 / 花卉 / 动物 / 近景人脸特写，小众审美产品图；建议 3:4 近景。<br>**调用 / 安装**：`$pixel-style-poster-skill`</sub>

<p align="center">
  <img src="docs/images/design/concept-muted-zine-poster.jpg" width="420" alt="低饱和 zine 海报 Muted Zine Poster 示例">
</p>

<sub>**16 · 低饱和 zine 海报 Muted Zine Poster** · 📰 纸刊·编辑海报<br>[**moonlin1213/muted-zine-poster-v01**](https://github.com/moonlin1213/muted-zine-poster-v01) ![GitHub Repo stars](https://badgen.net/github/stars/moonlin1213/muted-zine-poster-v01)<br>基于 gc-minimal-zine-poster v0.1 的「安静版」二创：去掉高饱和色块要求，只用 muted 灰阶或极淡 wash，增加破碎拼贴变体与档案式微文本。70% 以上留白、近乎单色，画面元素极少、情绪单一但呼吸感更强。<br>**适合**：雨天、旧书、海边、回忆等低饱和情感表达，日记感海报。<br>**调用 / 安装**：`/skill:gc-muted-zine-poster-v0-1`，放到 `~/.agents/skills/` 或 `~/.kimi-code/skills/`</sub>

<p align="center">
  <img src="docs/images/design/concept-outsider-art.jpg" width="420" alt="局外人艺术海报 Outsider Art 示例">
</p>

<sub>**17 · 局外人艺术海报 Outsider Art** · 🖨️ 风格转译<br>[**fihaaade/skills**](https://github.com/fihaaade/skills) ![GitHub Repo stars](https://badgen.net/github/stars/fihaaade/skills)<br>`outsider-art`：把照片（仅作语义参考）或文字主题转换成密集、平摊、天真的 Outsider Art 海报——世界是平摊的（混合投影，地面像地图、物体正立），密纹成静（大块平面色区各带一种统一手作纹理），色窄成静（纸白 + 暖墨黑 + 2–4 个低饱和色），一枚亮色，人是刻度（微小无脸人物）。同仓库还有 `phosphor-relay-style`（拍屏幕不拍现场的荧光转播质感）与 `starlit-relic`。<br>**适合**：城镇、市集、球场等有活动的场景做成民艺印刷海报。<br>**调用 / 安装**：复制 `outsider-art` 目录到 skills 目录，调用 `$outsider-art-v1`</sub>

<p align="center">
  <img src="docs/images/design/deconstructed-duotone-poster.jpg" width="420" alt="解构双色海报 Deconstructed Duotone Poster 示例">
</p>

<sub>**18 · 解构双色海报 Deconstructed Duotone Poster** · 🖨️ 风格转译<br>[**Lixorn/deconstructed-duotone-poster**](https://github.com/Lixorn/deconstructed-duotone-poster) ![GitHub Repo stars](https://badgen.net/github/stars/Lixorn/deconstructed-duotone-poster)<br>先识别照片主体，再把主体拆成一组平面图形，做成双色、柔光、纸纹和胶片颗粒感的编辑海报。四种版式：3:4 竖版九宫格、3:4 竖向四联画、4:3 横版六宫格、4:3 横向四联画；每个格子不重复画同一张照片，而是挑轮廓、动作、材质和局部特征分别表达。米白纸底固定，另一种主题色由你指定，底部两行小字 + 主体图标。无照片时也可按文字主题生成。<br>**适合**：灵感素材、量产艺术海报；提前裁成 3:4 或 4:3。<br>**调用 / 安装**：clone 完整文件夹到 `~/.codex/skills/`（版式参考图必须一起保留）</sub>

<p align="center">
  <img src="docs/images/design/photo-to-organic-knit.jpg" width="420" alt="毛线针织海报 Photo to Organic Knit 示例">
</p>

<sub>**19 · 毛线针织海报 Photo to Organic Knit** · 🖨️ 风格转译<br>[**NalaZhang27/photo-to-organic-knit**](https://github.com/NalaZhang27/photo-to-organic-knit) ![GitHub Repo stars](https://badgen.net/github/stars/NalaZhang27/photo-to-organic-knit)<br>把照片重新创作为具有概念设计感和手工质感的毛线针织艺术海报：不是叠织物滤镜，而是先把元素分成保留 / 转换 / 舍弃三组，再重新设计构图。画面融合钩针、针织、圈圈纱、毛毡、松散纤维、不规则织物边缘、编辑式留白，以及单根毛线组成的标题；保持原图画幅方向。<br>**适合**：森林、火车、自然题材做温暖触感的海报。<br>**调用 / 安装**：复制 `photo-to-organic-knit` 到 Codex skills 目录</sub>

<p align="center">
  <img src="docs/images/design/joy-calm-woodcut-zine.jpg" width="420" alt="沉静木刻纸刊 Calm Woodcut Zine 示例">
</p>

<sub>**20 · 沉静木刻纸刊 Calm Woodcut Zine** · 📰 纸刊·编辑海报<br>[**joygoogl000-spec/joy-calm-woodcut-zine**](https://github.com/joygoogl000-spec/joy-calm-woodcut-zine) ![GitHub Repo stars](https://badgen.net/github/stars/joygoogl000-spec/joy-calm-woodcut-zine)<br>把照片、主题、语句、物件、情绪或内容简报，转化为一张沉静的日韩独立杂志木刻线条海报：主体以一幅浑然一体的木刻场景呈现于微光纸面，辅以结构刻线、应景着色、局部形态抽象与微型字体排版。<br>**适合**：想要版画质感而非手绘或抽象色块的纸刊封面。<br>**调用 / 安装**：clone 到 Codex skills 目录后按名称调用</sub>

<p align="center">
  <img src="docs/images/design/concept-dreamy-motion.jpg" width="420" alt="梦幻动态编辑 Dreamy Motion Editorial 示例">
</p>

<sub>**21 · 梦幻动态编辑 Dreamy Motion Editorial** · 🖨️ 风格转译<br>[**lzs0594/dreamy-motion-editorial**](https://github.com/lzs0594/dreamy-motion-editorial) ![GitHub Repo stars](https://badgen.net/github/stars/lzs0594/dreamy-motion-editorial)<br>把普通随手拍变成高级、朦胧、梦幻、带动态模糊氛围的视觉图像。不是加雾加光晕：先提取语义核心（脸、手势、物件、剪影或关系），决定 Keep / Fade / Remove，再用真实的慢门拖影、风动、光影流动、玻璃反射、蒸汽、飞鸟或交通掠影构建「动态留白」，三层景深、主体清晰环境溶解。输出中英图生图提示词、负面词、保真约束与参数建议。<br>**适合**：人物街拍 → 艺术写真、城市老街 → 电影感海报、情侣 / 宠物照。<br>**调用 / 安装**：clone 到 skills 目录后调用</sub>

<p align="center">
  <img src="docs/images/design/threefold-memory.jpg" width="420" alt="旅行记忆三联画 Threefold Memory 示例">
</p>

<sub>**22 · 旅行记忆三联画 Threefold Memory** · 📰 纸刊·编辑海报<br>[**Starryear/S-002-Starryear-Threefold-Memory**](https://github.com/Starryear/S.002-Starryear-Threefold-Memory) ![GitHub Repo stars](https://badgen.net/github/stars/Starryear/S.002-Starryear-Threefold-Memory)<br>一张照片，三种记忆状态：上面是 AI 对画面色彩、形状和光线的抽象重构（What I saw），中间保留原始照片（What happened），下面把路线、方向和情绪变成一张「记忆地图」（What stayed）。v2 提供 Skill + Master prompt，v1 作为归档保留。<br>**适合**：旅行照做成有叙事结构的收藏页。<br>**调用 / 安装**：下载 v2.2.1 ZIP 或 clone，根目录 `SKILL.md` 指向最新版</sub>

<p align="center">
  <img src="docs/images/design/image-words.jpg" width="420" alt="一图三海报 Image-Words 示例">
</p>

<sub>**23 · 一图三海报 Image-Words** · 📰 纸刊·编辑海报<br>[**fry-haha/image-words**](https://github.com/fry-haha/image-words) ![GitHub Repo stars](https://badgen.net/github/stars/fry-haha/image-words)<br>先理解一张照片的主体、情绪、运动方向、可消失区域和可生长边界，再生成三张不同方向的 3:4 编辑艺术海报，构成一个「海报家族」：第一眼仍能认出原照片，主变换从原图生长出来，每个辅助元素都要有存在理由。附可选的 GPT Image API 工作流。<br>**适合**：一张照片想要多种方向备选、做系列稿。<br>**调用 / 安装**：Codex Skill，需照片输入<br>**注意**：非商用许可。</sub>

<p align="center">
  <img src="docs/images/design/concept-vinyl.jpg" width="420" alt="虚构黑胶发行 Vinyl Image Generator 示例">
</p>

<sub>**24 · 虚构黑胶发行 Vinyl Image Generator** · 🖨️ 风格转译<br>[**liigoQi/vinyl-image-generator**](https://github.com/liigoQi/vinyl-image-generator) ![GitHub Repo stars](https://badgen.net/github/stars/liigoQi/vinyl-image-generator)<br>将一句话、一段记忆、一种情绪、一则故事、一件物品、一处地点或一张源图像，转化为一套浑然天成的虚构黑胶唱片发行实物：一张 4:3 产品摄影，包含同一虚构唱片的四件关联实物——正面封套、A 面唱片、B 面唱片、背面封套。会虚构艺术家、厂牌、目录号、发行史与曲目，并在可联网时核对艺人名不与真实乐队撞名。<br>**适合**：情绪 / 故事的实物化表达、音乐类内容封面。<br>**调用 / 安装**：Codex Skill，按名称调用</sub>

<p align="center">
  <img src="docs/images/design/crystalize.jpg" width="420" alt="水晶插画 Crystalize 示例">
</p>

<sub>**25 · 水晶插画 Crystalize** · 🖨️ 风格转译<br>[**NalaZhang27/crystalize-skill**](https://github.com/NalaZhang27/crystalize-skill) ![GitHub Repo stars](https://badgen.net/github/stars/NalaZhang27/crystalize-skill)<br>把照片重构为极简水晶插画：从照片中提取关键元素，用通透晶面、清晰的不规则切边、留白纸张与简短题名重新绘制画面。<br>**适合**：建筑、湖景、静物等有清楚体块的照片。<br>**调用 / 安装**：`$crystalize Transform this photograph.`</sub>

<p align="center">
  <img src="docs/images/design/photo-window-poster.jpg" width="420" alt="几何情绪窗口海报 Photo Window Poster 示例">
</p>

<sub>**26 · 几何情绪窗口海报 Photo Window Poster** · 📰 纸刊·编辑海报<br>[**yzfly/skills · photo-window-poster**](https://github.com/yzfly/skills) ![GitHub Repo stars](https://badgen.net/github/stars/yzfly/skills)<br>本仓库维护者把小小东（XXD）的另一段爆款提示词封装成 Skill：3:4 竖版、上下严格 1:1。上半原图只做轻微高级调色；下半提取主体、轮廓、姿态与叙事关系，放进一个窄长、低饱和的几何「情绪窗口」——色块方向随主体走势横 / 竖 / 斜，主体局部越界破框，大面积留白，配色从照片提取并柔化为雾蓝、浅青、米白、淡粉、暖灰，再从画面情绪提炼一个简短标题与几行细字。Skill 加了读图 → 定窗口 → 定配色文案 → 生成 → 8 项质检的工序，中英文两版提示词。<br>**适合**：人物、动物、植物、建筑、器物、食物、风景做高端地产 / 奢侈品 / 美学杂志感海报。<br>**调用 / 安装**：`npx skills add yzfly/skills@photo-window-poster -g -y`<br>**注意**：配图为概念示意，非模型实际输出。</sub>

<p align="center">
  <img src="docs/images/design/pixel-sprite.jpg" width="420" alt="像素精灵 Pixel Sprite 示例">
</p>

<sub>**27 · 像素精灵 Pixel Sprite** · 🧩 品牌·图标·网页<br>[**yzfly/skills · pixel-sprite**](https://github.com/yzfly/skills) ![GitHub Repo stars](https://badgen.net/github/stars/yzfly/skills)<br>本仓库维护者出品。把参考图里的主体**一比一**转成 32×32 复古游戏像素图标：先写「主体特征卡」锁住造型、比例、姿态、配色与识别元素，再套上严格 1 像素网格、硬边、6–8 色有限色板、纯白背景的完整约束，生成后按 8 项清单质检。中英双语 prompt 模板可直接复用。<br>**适合**：App 图标 / favicon、品牌吉祥物、商品小图、社群头像、游戏素材。<br>**调用 / 安装**：`npx skills add yzfly/skills@pixel-sprite -g -y`</sub>

<p align="center">
  <img src="docs/images/design/breathing-brand.jpg" width="420" alt="呼吸感品牌全案 Breathing Brand 示例">
</p>

<sub>**28 · 呼吸感品牌全案 Breathing Brand** · 🧩 品牌·图标·网页<br>[**yzfly/skills · breathing-brand**](https://github.com/yzfly/skills) ![GitHub Repo stars](https://badgen.net/github/stars/yzfly/skills)<br>本仓库维护者出品。拒绝廉价感：很多品牌出海看起来廉价，是因为视觉太满太乱。这个 Skill 用固定的设计逻辑一场对话产出出海品牌视觉全案——🔵 高纯度色块 + 留白（全案只有三个色，主色块 ≤ 40%、留白 ≥ 45% 写成硬指标）、🔗 线条即链接（一根流动单线作为唯一图形语言）、🙂 线条 Emoji（8 个同线宽表情）、💼 实战落地（独立站首屏、社媒头像封面、名片、帆布袋、PIN、贴纸页六件物料各一段生图提示词），出稿前过 12 项反廉价感审查，并给一份可直接发社媒的全案展示文案。<br>**适合**：出海 / 国际化品牌、社区、独立开发者产品的 VI 起稿与周边。<br>**调用 / 安装**：`npx skills add yzfly/skills@breathing-brand -g -y`<br>**注意**：CC BY-NC 4.0。</sub>

<p align="center">
  <img src="docs/images/design/arch-kele-structure-photo.jpg" width="420" alt="建筑解构水彩 Arch Kele Structure Photo 示例">
</p>

<sub>**29 · 建筑解构水彩 Arch Kele Structure Photo** · 🖨️ 风格转译<br>[**Architect-kele/arch-kele-structure-photo**](https://github.com/Architect-kele/arch-kele-structure-photo) ![GitHub Repo stars](https://badgen.net/github/stars/Architect-kele/arch-kele-structure-photo)<br>把照片转换成克制、清晰的水彩分层结构研究图：建筑、物件拆成真实可重组的结构层级（爆炸结构 + 分析线稿 + 水彩质感），室内 / 街景转成前中后景深度层，人物动植物只做整体轮廓不做解剖式拆分。一次交付两张：纯净版，以及右上角嵌入未重绘原照片的原图版（由前者确定性合成）。默认 3:4。<br>**适合**：建筑摄影、地标、产品结构讲解图。<br>**调用 / 安装**：clone 到 `~/.codex/skills/arch-kele-structure-photo/`</sub>

<p align="center">
  <img src="docs/images/design/concept-pantone.jpg" width="420" alt="潘通相框海报 Pantone Photo Posters 示例">
</p>

<sub>**30 · 潘通相框海报 Pantone Photo Posters** · 📰 纸刊·编辑海报<br>[**laurent-7bk/Aigc-Skills**](https://github.com/laurent-7bk/Aigc-Skills) ![GitHub Repo stars](https://badgen.net/github/stars/laurent-7bk/Aigc-Skills)<br>`create-pantone-photo-posters`：把照片做成高级潘通风格相框摄影海报——白色相框、克制的主体自然穿出框外、低饱和背景，从照片提取主色并标注潘通近似色号标签，支持对同一系列海报继续修改。<br>**适合**：产品图、人像、静物做成色卡感封面。<br>**调用 / 安装**：复制 `create-pantone-photo-posters` 目录到 skills 目录</sub>

<p align="center">
  <img src="docs/images/design/concept-travel-sketch.jpg" width="420" alt="旅行速写 Photo to Travel Sketch 示例">
</p>

<sub>**31 · 旅行速写 Photo to Travel Sketch** · 🖨️ 风格转译<br>[**liigoQi/photo-to-travel-sketch**](https://github.com/liigoQi/photo-to-travel-sketch) ![GitHub Repo stars](https://badgen.net/github/stars/liigoQi/photo-to-travel-sketch)<br>把照片转化为一张 10–15 分钟观察式旅行速写：暖米白纸大量留白、游走的炭笔勾线（不是建筑制图）、可见的干头马克笔笔触、从原图提取的灰调压缩色板；靠剪影、视角、前后遮挡与至多五处关键细节保留辨识度。<br>**适合**：街景、建筑、风景、旅行记忆的速写本风格。<br>**调用 / 安装**：`$photo-to-travel-sketch`</sub>

<p align="center">
  <img src="docs/images/design/concept-ink-wash.jpg" width="420" alt="写意水墨 Ink Wash Photo 示例">
</p>

<sub>**32 · 写意水墨 Ink Wash Photo** · 🖨️ 风格转译<br>[**BigFish-zZz/bigfish-ink-wash-photo**](https://github.com/BigFish-zZz/bigfish-ink-wash-photo) ![GitHub Repo stars](https://badgen.net/github/stars/BigFish-zZz/bigfish-ink-wash-photo)<br>把照片重构为当代中国写意水墨：寥寥数笔、大面积留白，只保留关键识别锚点。强制毛笔在生宣上的中锋、侧锋、飞白、破墨、积墨等真实笔法，色彩只作为墨中淡彩，明确排斥西式水彩和透明叠色滤镜；横图锁 16:9、竖图锁 9:16，人物的身份与姿态几何严格保留。<br>**适合**：山水、水面、船、古建、人物剪影；东方意境封面。<br>**调用 / 安装**：`$bigfish-ink-wash-photo`，图生图模式必须附原照片</sub>

<p align="center">
  <img src="docs/images/design/handdrawn-photo-poster.jpg" width="420" alt="书页邮票海报 Handdrawn Photo Poster 示例">
</p>

<sub>**33 · 书页邮票海报 Handdrawn Photo Poster** · 📰 纸刊·编辑海报<br>[**luji12/handdrawn-photo-poster**](https://github.com/luji12/handdrawn-photo-poster) ![GitHub Repo stars](https://badgen.net/github/stars/luji12/handdrawn-photo-poster)<br>把日常照片改造成带有轻微书本载体、居中手绘邮票和克制 ZINE 文案的 3:4 编辑海报：默认「打开的书跨页」，左页保留原照片，右页暖象牙白纸上居中一枚邮票——从照片中提取 3–5 个可辨认的小物件，用统一的高饱和、硬边、角切二维绘画重新组织，标题在上、微文在下。<br>**适合**：想保留照片真实感、又要一点手作物件趣味的日常记录。<br>**调用 / 安装**：`$handdrawn-photo-poster`</sub>

<p align="center">
  <img src="docs/images/design/vintage-travel-ticket.jpg" width="420" alt="老式记忆门票 Vintage Travel Ticket 示例">
</p>

<sub>**34 · 老式记忆门票 Vintage Travel Ticket** · 🖨️ 风格转译<br>[**hongfamonvAI/vintage-travel-ticket**](https://github.com/hongfamonvAI/vintage-travel-ticket) ![GitHub Repo stars](https://badgen.net/github/stars/hongfamonvAI/vintage-travel-ticket)<br>把旅行、城市街巷、风景、个人记忆或美食照片，重绘成一张 20 世纪中后期气质的中文老式门票。不是旧纸滤镜：每次先从 16 类结构原型抽取完整票券 DNA，再联动比例、版式、纸张（18 套配色）、套色、插画语言（14 种）、字体角色（16 套）与印刷做旧；首次只问地点 / 景区 / 美食名称，可带姓名与纪念日期，每次只交付一张独立门票。<br>**适合**：旅行纪念、城市地标、美食打卡做成可收藏的票根。<br>**调用 / 安装**：clone 到 `~/.codex/skills/vintage-travel-ticket`，上传照片说「做成老式门票」</sub>

<p align="center">
  <img src="docs/images/design/xxd-panel-070.jpg" width="420" alt="厚涂治愈岛 XXD Panel 070 示例">
</p>

<sub>**35 · 厚涂治愈岛 XXD Panel 070** · 📰 纸刊·编辑海报<br>[**nevertoday/xxd-panel-070**](https://github.com/nevertoday/xxd-panel-070) ![GitHub Repo stars](https://badgen.net/github/stars/nevertoday/xxd-panel-070)<br>「小东 × 手绘 × 厚涂」：每张照片单独输出一张 3:4 高级设计海报，上下两区严格 1:1。上半保留原照片（身份、结构、姿态、真实质感、原有色彩氛围，只做轻微高级调色，可自然扩展环境但不拉伸主体）；下半提取最具识别性的主体、轮廓、姿态与叙事关系，用手绘描边 + 明亮厚涂 / 半透明色块（水粉、水彩、粉彩、少量油画笔触）重构成微缩主体 + 大面积暖白留白 + 打字机式小字的出版感画面。支持上下 / 左右 / 纯设计 / 多比例 / 四端壁纸与批量目录处理，五语原始提示词。同作者 **XXD Panel 系列** 40+ 个编号 Skill，各有一种风格：[100 民艺叙事插画](https://github.com/nevertoday/xxd-panel-100)、[028 等距纸雕微缩](https://github.com/nevertoday/xxd-panel-028)、[060 禅意黑形留白](https://github.com/nevertoday/xxd-panel-060)、[061 剪纸水粉蜡笔](https://github.com/nevertoday/xxd-panel-061)、[092 钢笔排线](https://github.com/nevertoday/xxd-panel-092)、[073 剖面等距建筑](https://github.com/nevertoday/xxd-panel-073)……见 [作者主页](https://github.com/nevertoday?tab=repositories&q=xxd-panel)。<br>**适合**：人像、建筑、动物、植物、器物照片做成明亮治愈的封面 / 海报 / 壁纸。<br>**调用 / 安装**：「用 XXD Panel 070 帮我处理这张图，先推荐最合适的构图和尺寸」<br>**注意**：非标准许可，见仓库 LICENSE。</sub>

<p align="center">
  <img src="docs/images/design/concept-bauhaus.jpg" width="420" alt="包豪斯抽象构成 Bauhaus Abstract Composer 示例">
</p>

<sub>**36 · 包豪斯抽象构成 Bauhaus Abstract Composer** · 🖨️ 风格转译<br>[**zhangshuaige12138-create/bauhaus-abstract-composer**](https://github.com/zhangshuaige12138-create/bauhaus-abstract-composer) ![GitHub Repo stars](https://badgen.net/github/stars/zhangshuaige12138-create/bauhaus-abstract-composer)<br>设计师的「焚决」：把建筑、街道、山川、人物全部拆成最基础的点、线、面。保留原本的构图、大轮廓关系、空间层次与明暗节奏，去掉纹理和细节，只用红、黄、蓝、黑、白（少量米白 / 浅灰辅助）重新组织画面，大面积留白，做成一张现代主义展览海报。点有五级尺寸规则，不允许写实与装饰堆砌。照片不一定只能记录现实，也可以成为设计本身。<br>**适合**：建筑、城市、风景、人物剪影做现代主义海报。<br>**调用 / 安装**：复制到 Codex skills 目录后按 `bauhaus-abstract-composer` 调用</sub>


#### 🧭 选型指南：先想清楚要不要原图出现

| 问题 | 建议 |
| :--- | :--- |
| **要保留照片的真实质感？** | 选 photo-revival / photo-relic / photo-abstract / travel-photo-abstraction / gathered-scenes / threefold-memory / zine-postcard / handdrawn-photo-poster / sticker-card / pantone。这一组**必须提供原图**。 |
| **只想快速出一张有氛围的海报？** | 选 gc-minimal / mono-color / muted / woodcut / pixel-style / deconstructed-duotone / vinyl / outsider-art。它们对照片依赖低，一句话也能跑。 |
| **提前处理比例** | 这些 Skill 都对比例敏感：deconstructed-duotone 提前裁成 3:4 或 4:3；travel-photo-abstraction、gathered-scenes 更适合竖图；pixel-style 生成后通常还要再裁成 3:4；ink-wash 会锁 16:9 / 9:16。 |
| **认真挑原图** | 两个标准：**主体清楚 + 关系清楚**。有明确主体、景别、空间层次和明暗关系的照片，抽象类与重绘类都更稳。 |
| **稳定性** | 越接近原图越可控：photo-relic、photo-abstract 基本指哪打哪；越依赖重绘随机性越强：photo-revival、gathered-scenes 偶尔给出意料之外的结果——抽卡也是出神图的来源。 |

#### 📐 原图保留度对照（同一张旅行照的五种可能）

| Skill | 核心特点 | 原图保留度 | 适合 |
| :--- | :--- | :---: | :--- |
| photo-abstract-editorial | 原图 + 同源抽象面板，不篡改照片像素 | 最高（约 60%） | 本身拍得不错、想多一点设计感 |
| morandi-cinematic-poster | 原照 + 电影标题排版，莫兰迪色调 | 高（约 70%） | 电影海报、杂志封面感，人像与旅行照 |
| scenes-gathered-zine | 实景拼贴，手撕纸边 + 简化插画场域 | 高（约 35–45%） | 纸刊感、拼贴质感，玩法最多 |
| gc-minimal-zine-poster | 极致留白 + 单一焦点 + 一个高饱和色 | 低（可参考可不用） | 最安静、最克制的海报 |
| scene-distillation-zine | 影像蒸馏，不保留原图，只提炼语义重创作 | 零（完全原创插画） | 从照片出发做全新艺术创作 |

<details>
<summary><b>实景拼贴进阶：七条黄金规则 + 可复制指令</b>（点开）</summary>

1. **人物实景 100% 保留**：人物区域保留原图像素、色调、细节，不重绘、不改色、不磨皮、不换衣服。
2. **原图比例不变**：不裁剪、不拉伸，构图变化靠撕纸和留白实现。
3. **景深分层撕纸**：前景（人物 / 近物）保留最多实景，中景（建筑 / 树木 / 水面）部分插画，背景（远山 / 天空）可完全插画或留白。
4. **沿真实景物轮廓撕**：人物剪影、山脊线、树冠、岸线、屋顶——撕纸边跟着景物走。
5. **禁止贯穿画面的统一撕纸线**：这是 AI 最常犯的错，必须明确禁止「中间一条横线、上插画下照片」。
6. **衔接困难就留白**：空白纸与图像比例 6:4 甚至 7:3 都正常。
7. **真实区域不加滤镜不加纹理**：纸张纹理只出现在插画区和留白区。

```text
用 scenes-gathered-zine-v1-3 实景拼贴风格处理这张照片。要求：
1. 【人物/主体】100% 保留原图像素、色调、细节，不重绘不改色。
2. 原图比例不变，不裁剪不拉伸。
3. 景深分层撕纸：前景沿【人物/物体】轮廓撕，中景沿【建筑/树木/水面】轮廓撕，背景沿【山峰/天空】轮廓处理。
4. 撕纸边必须沿真实景物轮廓，不允许出现贯穿画面的统一横线。
5. 衔接困难的地方直接留空白纸，不要硬接。
6. 真实照片区域保持原图像素色调，不加滤镜不加纹理。
7. 一个高饱和色作为结构色，从照片中【某个物体】提取。
```

**必须用图生图**（image-to-image / image_edit），不能用文生图：文生图只能做到「风格类似」，人物的脸、衣服、姿势都会变。发现人物变了，先检查模式。其他技巧：指定结构色来源（「从橙红色相机提取」）；指定微文本语言与字数（「中文微文本，8 字以内」）；纯风景照可大胆用影像蒸馏；不满意直接指出问题 regenerate 一次。

</details>

#### ✍️ 可直接复制的提示词：现代东方编辑美学海报（大色域 + 微场景）

> 不是浓烈的色彩，也不是复杂的设计，而是宣纸般的留白、植物拓印的纹理、青绿与靛蓝的自然色调，以及画面里人与自然相处的宁静。这段在社交平台流传的提示词把这种「新中式 / 国风编辑海报」拆成了两条可控规则：**大色域**负责远看的识别度，**微场景**负责近看的故事。不依赖 Skill，填完八个空直接粘给任意图像模型（GPT Image 2 / Nano Banana Pro / 即梦 / Midjourney 等）即可。

**先填这八个空**（留空模型就会自己编，画面容易散）：

| 占位符 | 填什么 | 示例 |
| :--- | :--- | :--- |
| 【海报主题】 | 活动内容，一句话说清 | 山野草木染工作坊 |
| 【主标题】 | 画面主标题，2–6 字最稳 | 草木之间 |
| 【主色域】 | 大面积主色，1–2 个 | 青绿 + 宣纸白（或靛蓝 + 米白、赭石 + 月白） |
| 【微场景】 | 只占 2%–5% 的那一小块场景 | 檐下晾布的一角 |
| 【人物动作】 | 人物正在做的具体动作 | 蹲身翻看刚染好的布 |
| 【文化元素】 | 少量真正参与场景的器物 | 陶罐、竹篮、染布、晾竿 |
| 【活动信息】 | 英文名 / 日期 / 地点 / 类型 | HERBAL DYEING · 2026.10.18 · 杭州 |
| 【画幅比例】 | 输出比例 | 3:4 竖版 |

<details>
<summary><b>完整提示词（点开复制）</b></summary>

```text
【海报主题】
【主标题】
【主色域】
【微场景】
【人物动作】
【文化元素】
【活动信息】
【画幅比例】

设计一张具有现代东方编辑美学的文化活动海报，以「大色域 + 微场景」作为核心构成方法，并融合纸本拼贴、水彩与天然颜料的材料质感。

画面首先建立一个清晰而有视觉重量的【主色域】。使用大面积、不规则、具有自然边缘的纸本色块承担主要构图，根据【海报主题】让色块通过层叠、围合、错位、穿插、悬挂、延伸或负空间关系形成抽象空间。色块可以暗示山势、庭院、工坊、染布、陶窑、林地等，但不要直接画成普通写实场景。

纸本色块必须具有明显而高级的真实材料感：天然长短纤维、手工纸浆颗粒、水彩或矿物颜料沉积、轻微压痕、自然浓淡、大尺度色差与不规则撕纸边缘。材质丰富但整体保持干净、完整、哑光、有呼吸感。避免脏污、黄斑、严重褪色、随机斑驳、强噪点和廉价仿古效果。

大色域是画面的第一视觉。远看时应首先看到清楚的大形、色彩关系和空间结构，即使缩小成社交媒体信息流尺寸仍然具有明显识别度。不要依赖细小文字或复杂细节才能成立。

在大片色块形成的空间中加入一个尺度很小但叙事完整的【微场景】。人物与道具整体只占画面约 2%–5%，人物正在真实地执行【人物动作】，不直视镜头、不摆拍。微场景需要让观众靠近以后才发现，并通过动作关系讲清一个小故事。

根据主题自然加入少量【文化元素】，例如陶器、手工纸、染布、竹篮、茶具、植物、古琴、纸鸢、木桌、工具等。器物应真正参与场景，不要为了装饰而堆砌，也不要做成整齐的商品陈列。

画面可以设置一个面积极小的视觉点睛色，例如朱砂红、暖橙、枯金或灯火色，通常控制在整体面积的 1%–3%。点睛色应与主题发生关系，例如窑火、印记、器物、染材或自然光点，而不是随意添加装饰。

主标题【主标题】使用精致、克制的中文宋体、明朝体或具有现代出版气质的字体。标题字号保持中小尺度，不使用巨大 Typography，不让文字压过大色域。辅助英文、日期、地点和活动类型使用更小字号，形成清楚的信息层级，并保留充分留白。

排版避免规则居中和 PPT 式网格。优先使用不对称构图、大小反差、疏密变化、大面积留白、色块错位和前后遮挡，让文字像文化机构的编辑信息一样自然进入画面，而不是覆盖在视觉主体表面。
```

</details>

**用法要点**

1. **先过「缩略图测试」**：出图后缩到信息流尺寸再看一眼，认不出大形就是色块太碎，减少色块数量或加大留白重跑。
2. **微场景千万别放大**：人物与道具一旦超过 5%，画面就退化成普通插画；「不直视镜头、不摆拍」这两句不要删。
3. **点睛色要有来源**：窑火、印记、染材、灯火、朱砂章——说清它是什么，比只写「加一点红」稳得多。
4. **标题保持中小字号**：巨大 Typography 会直接压掉大色域，这套风格的高级感来自克制。
5. **负面词是质感的一半**：材质词（手工纸浆颗粒、矿物颜料沉积、撕纸边）和禁止词（脏污、黄斑、强噪点、廉价仿古）要一起给。
6. **想要更稳定的产出**，可以配合本专题同属编辑海报路数的 Skill 使用：[gc-minimal-zine-poster](https://github.com/LiamGvchi/gc-minimal-zine-poster)（大留白单焦点）、[mono-color-skill](https://github.com/yanliudesign/mono-color-skill)（单色印刷网格）、[bigfish-ink-wash-photo](https://github.com/BigFish-zZz/bigfish-ink-wash-photo)（写意水墨方向）。

#### 🧰 配套资源

| 资源 | 说明 |
| :--- | :--- |
| [**Koboyo Icons**](https://koboyo.com/icons) | 23 万+ 手绘风 SVG 图标，个人与商用全免费、无需署名、无需注册，`currentColor` 可直接换色。搜索按分组与同义词匹配（搜「oops」出 facepalm、「deploy」出 rocket），风格统一，是给上面这些海报与网页配图标的好来源。官方提供 [MCP 服务](https://koboyo.com/mcp)，创建 key 后编码助手可直接搜图标、在画布上画图与做幻灯片；社区打包版 [zakeri-dev/koboyo-icon](https://github.com/zakeri-dev/koboyo-icon) 是 React / Next 图标包 + 可搜索画廊。许可禁止把图标本身再打包成图标库或竞品分发。 |

<sub>配图均取自各仓库 README 示例并缩放，版权归原作者所有；标注「风格示意 / STYLE CONCEPT」「概念示意」的图片是本仓库为未提供示例图的 Skill 手绘的风格概念图，不是该 Skill 的实际输出，仅帮助理解风格方向。如需高清原图与更多案例请进入对应仓库。</sub>

---

## 🎓 教育与学习 Skills 专题 (Education & Learning)

> 前几个月大家还在卷怎么让 AI 少说废话、省 token；到了 2026 年 8 月风向变了，开始有人让 AI 反过来教人。skills.sh 榜单上安装量过万的教育类 Skill 两只手数不过来，这里挑最值得装的。**先想清楚要补什么短板，比装完再卸载省心。**

#### 🔥 最火的五个

| 视觉配图 | Skill |
| :---: | :--- |
| <img src="docs/images/edu/teach.jpg" width="220" alt="mattpocock/skills · teach"> | [**mattpocock/skills · teach**](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach) ![GitHub Repo stars](https://badgen.net/github/stars/mattpocock/skills)<br>断层第一的 `teach`（skills.sh 安装量 60 万+）。不是问一句答一句：先把当前目录当成「教学工作区」，写下 `MISSION.md` 摸清你为什么学、学到哪，再产出一节节自包含的 HTML 课程（`lessons/`）、参考速查（`reference/`）和学习记录（`learning-records/`）。刻意区分「流畅度」与「长期存储强度」，用检索练习、间隔重复、交错练习设计课程；隔两天再打开，它记得你哪块薄弱，会回头再考一遍。教的是 Git、调试、测试、交付这类实战基本功。安装：`npx skills add mattpocock/skills@teach`。 |
| <img src="docs/images/edu/learn-claude-code.jpg" width="220" alt="shareAI-lab/learn-claude-code"> | [**shareAI-lab/learn-claude-code**](https://github.com/shareAI-lab/learn-claude-code) ![GitHub Repo stars](https://badgen.net/github/stars/shareAI-lab/learn-claude-code)<br>「Bash is all you need」：从 0 到 1 用 Python 写一个 nano 版 Claude Code 式 agent harness。第一节搭最小循环，一路到子 agent、上下文压缩、任务系统，最后做出多 agent + Worktree 隔离。跟着写一遍，你就看懂每天帮你干活的 agent 肚子里怎么转：prompt 怎么拼、上下文怎么管、权限怎么控。中 / 英 / 日三语 README，MIT。 |
| <img src="docs/images/edu/academic-research-skills.jpg" width="220" alt="Imbad0202/academic-research-skills"> | [**Imbad0202/academic-research-skills**](https://github.com/Imbad0202/academic-research-skills) ![GitHub Repo stars](https://badgen.net/github/stars/Imbad0202/academic-research-skills)<br>写论文一条龙：研究 → 写作 → 审稿 → 修改 → 定稿五步，`/ars-plan` 用苏格拉底式对话帮你搭论文结构。最值钱的是审稿：AI 站到审稿人角度把论文从头批到尾，等于免费预审。明确「AI 是副驾驶不是驾驶员」：不替你写、不帮你藏 AI 痕迹，做的是找文献、核引文（每条引用带定位锚点，可选逐条回源审计）、查数据、查逻辑一致性。`/plugin marketplace add Imbad0202/academic-research-skills` 30 秒装好；Codex 用户看 [academic-research-skills-codex](https://github.com/Imbad0202/academic-research-skills-codex)。CC BY-NC 4.0。 |
| <img src="docs/images/edu/structured-learning.jpg" width="220" alt="GlacierXiaowei/structured-learning-skill"> | [**GlacierXiaowei/structured-learning-skill**](https://github.com/GlacierXiaowei/structured-learning-skill) ![GitHub Repo stars](https://badgen.net/github/stars/GlacierXiaowei/structured-learning-skill)<br>中文原生的「结构化学习」私教。两个档位：3 步精简模式突击考试，7 步详细模式系统学习；按你的环境自动降级（MCP / 文件 / 纯上下文三档）。面向考试：考点、题型模板、评分标准，学完真出题、判分，记着你上次错在哪，下次先把薄弱处拎出来。`npx skills add glacierxiaowei/structured-learning`，Apache-2.0。 |
| <img src="docs/images/edu/education-agent-skills.jpg" width="220" alt="GarethManning/education-agent-skills"> | [**GarethManning/education-agent-skills**](https://github.com/GarethManning/education-agent-skills) ![GitHub Repo stars](https://badgen.net/github/stars/GarethManning/education-agent-skills)<br>老师备课一条龙：165 个有教育学证据支撑的 Skill，覆盖 20 个领域——教学法、学习科学、课程设计、评估与评分标准、差异化教学……前 19 个领域面向教师与课程设计者，第 20 个面向学生（学习时 AI 该如何回应）。一位有 20 年国际学校经验的教育者所写，适配 Claude Code / Codex / Hermes，`claude plugin install <仓库地址>` 即装。CC BY-SA 4.0。 |

#### 📚 更多教育 / 学术 Skills

| 视觉配图 | Skill |
| :---: | :--- |
| <img src="docs/images/edu/k12-teacher-skills.jpg" width="220" alt="anthropics/k12-teacher-skills"> | [**anthropics/k12-teacher-skills**](https://github.com/anthropics/k12-teacher-skills) ![GitHub Repo stars](https://badgen.net/github/stars/anthropics/k12-teacher-skills)<br>Anthropic 官方与 Learning Commons 共建的 K-12 教师 Skills 及评测框架：标准对齐的教案生成、分层差异化教学、备课搭档、形成性检测（错误选项来自有文献记录的常见误解）。Claude for Teachers 内置，其他环境可作为插件安装。 |
| <img src="docs/images/edu/ai-research-feedback.jpg" width="220" alt="claesbackman/AI-research-feedback"> | [**claesbackman/AI-research-feedback**](https://github.com/claesbackman/AI-research-feedback) ![GitHub Repo stars](https://badgen.net/github/stars/claesbackman/AI-research-feedback)<br>经济学者 Claes Bäckman 的 10 个学术评审 Skill：8 个并行 agent 的完整审稿报告 `/review-paper`、轻量版、机械检查版、论文与代码一致性、预分析计划与基金申请评审、把 LaTeX 论文改写成政策简报、代码变更讲解 + 测验。 |
| <img src="docs/images/edu/paper-craft.jpg" width="220" alt="zsyggg/paper-craft-skills"> | [**zsyggg/paper-craft-skills**](https://github.com/zsyggg/paper-craft-skills) ![GitHub Repo stars](https://badgen.net/github/stars/zsyggg/paper-craft-skills)<br>论文工艺：丢一个 arXiv 链接，产出方法图、可视化幻灯片、深度解读文章甚至论文漫画，零配置一条命令。 |
| <img src="docs/images/edu/codex-claude-academic.jpg" width="220" alt="zLanqing/codex-claude-academic-skills"> | [**zLanqing/codex-claude-academic-skills**](https://github.com/zLanqing/codex-claude-academic-skills) ![GitHub Repo stars](https://badgen.net/github/stars/zLanqing/codex-claude-academic-skills)<br>三个面向科研人员的中文 Skills：论文阅读报告与学术 PPT / Word 生成、论文写作润色、科学计算，覆盖从文献阅读到成稿的研究工作流。 |
| <img src="docs/images/edu/academicforge.jpg" width="220" alt="HughYau/AcademicForge"> | [**HughYau/AcademicForge**](https://github.com/HughYau/AcademicForge) ![GitHub Repo stars](https://badgen.net/github/stars/HughYau/AcademicForge)<br>一站式学术写作与研究 Skills 平台，点开即用、按需配置。 |
| <img src="docs/images/edu/exam-prep.jpg" width="220" alt="Candlest/exam-prep-skill"> | [**Candlest/exam-prep-skill**](https://github.com/Candlest/exam-prep-skill) ![GitHub Repo stars](https://badgen.net/github/stars/Candlest/exam-prep-skill)<br>把大学课程材料整理成可复习结构，提取老师口头强调的重点，一题一题过考点。 |
| <img src="docs/images/edu/canvas.jpg" width="220" alt="vishalsachdev/canvas-mcp"> | [**vishalsachdev/canvas-mcp**](https://github.com/vishalsachdev/canvas-mcp) ![GitHub Repo stars](https://badgen.net/github/stars/vishalsachdev/canvas-mcp)<br>Canvas LMS 的 MCP 服务器：80+ 工具与 5 个面向学生和教师的 Agent Skill，适配 Claude、Cursor、Codex 等 40+ Agent。 |

<sub>learn-claude-code、paper-craft、AcademicForge、canvas-mcp 的配图取自各仓库官方素材；其余仓库未提供配图，卡片为本仓库制作的概念示意（已标注 NOT A SCREENSHOT），版权归各原作者。</sub>

#### 🧭 怎么选

| 你想 | 装这个 |
| :--- | :--- |
| 补编程基本功（Git、调试、测试、交付） | `teach` |
| 看懂 coding agent 的内部原理 | learn-claude-code |
| 写论文 / 投稿前预审 | academic-research-skills（配合 AI-research-feedback 做审稿） |
| 学生备考、系统学一门课 | structured-learning-skill、exam-prep-skill |
| 老师备课、出题、评分标准 | education-agent-skills、k12-teacher-skills |

> AI 没有取代老师，它接走的是出题、改作业、列大纲、写文献综述这些杂活。一个老师省下改作业的时间，就能多陪一个学生聊十分钟。

---

## 💡 背景与核心概念 (Background & Concepts)

本章节旨在深入解析 Claude Skills 的技术原理与应用场景，帮助开发者理解为何需要 Skills 以及如何正确构建它。

### 什么是 Agent Skills？

**Agent Skills（智能体技能）** 本质上是关于“**如何做（How-to）**”的知识编码。它不仅仅是提示词，更是智能体的行动指南。

*   **模块化与文件化 (Modularization & Documentation)**  
    在传统的 Prompt Engineering 中，我们往往将大量的指令、示例和约束条件塞入 System Prompt，导致上下文窗口（Context Window）迅速膨胀且难以维护。Anthropic 提出的 Skills 概念，旨在将这些程序性知识**模块化**、**文件化**。

*   **结构化定义 (Structured Definition)**  
    根据 `anthropics/skills` 官方规范，一个 Skill 不仅仅是一段提示词，它是一个包含结构化元数据（YAML Frontmatter）和详细指令（Markdown）的独立单元。
    > **示例**：一个“企业文档编写”的 Skill，不仅包含“语气正式、格式规范”的要求，还可能通过 `SKILL.md` 文件定义了如何调用 Python 脚本来处理 PDF 数据，或者如何验证 Excel 报表的准确性。

### 核心价值：上下文效率 (Context Efficiency)

Skills 的核心价值在于极大地提升了**上下文效率**。与 MCP (Model Context Protocol) 服务器预加载大量工具定义不同，Skills 往往采用“按需加载”或“渐进式披露”的策略。

*   **工作机制**：智能体可能首先读取一个高层级的 Skill 索引，仅在确认为“数据清洗任务”时，才动态加载具体的数据处理 Skill。
*   **类脑机制**：这种机制类似于人类专家在面对特定任务时调取特定的专业记忆，而非时刻保持所有知识在工作记忆中激活。这既节省了 Token，又减少了模型因信息过载产生的幻觉。

### 架构演进：代码优先 (Code-First)

在架构演进中，一个值得注意的趋势是**“代码优先（Code-First）”对纯文本工具调用的替代**。

*   **传统痛点**：传统的 MCP 工具调用（Tool Calling）往往涉及繁琐的 JSON 结构生成。这不仅消耗大量 Token，而且在处理复杂嵌套结构时容易出错。
*   **新范式**：Anthropic 的研究表明，通过让 Agent 编写并执行代码（如 Python 或 Bash 脚本）来调用 MCP 工具，可以显著降低 Token 消耗并提高任务成功率。
    > **示例**：与其让模型生成五个独立的 `read_file` 工具调用 JSON 来读取五个文件，不如让它编写一个 Python `for` 循环来批量读取。
*   **沙盒执行**：这种 **Sandboxed Code Execution（沙盒代码执行）** 模式，结合 MCP 的标准化接口，正在成为构建复杂 Agent 的主流范式。

---

## Agent Skill 开放标准 (Open Standard)

> **最新动态 (2025.12.18 Update)**: Claude 正式开放 Skill 标准，旨在统一智能体技能的描述与交互方式。

> **重要背景**: Agent Skills 开放标准已捐赠给 Linux Foundation 旗下的 **Agentic AI Foundation (AAIF)**，由中立的开放治理机构推动其演进，确保标准不被单一厂商绑定。

*   **AAIF 基金会**:  
    🌐 [https://aaif.io](https://aaif.io)

*   **官方标准网站**:  
    🌐 [https://agentskills.io](https://agentskills.io)

*   **GitHub 标准仓库**:  
    📂 [https://github.com/agentskills/agentskills](https://github.com/agentskills/agentskills)

#### ⚡️ 快速开发辅助
本仓库提供了 Skills 的标准描述文件，您可以直接复制以下文件内容提供给 AI，方便与 AI 协同开发符合标准的 Skills：
*   📄 **[agentskills.txt](./agentskills.txt)** (点击查看或下载)

---

## 📘 官方文档 (Official Documentation)

Anthropic 官方发布的关于 Agent Skills 的核心指南，是理解技术细节的权威来源。

> **📕 重磅推荐 — Claude 技能构建完全指南 (The Complete Guide to Building Skills for Claude)**
>
> Anthropic 官方出品，从基础概念、规划与设计、测试与迭代、分发与共享到模式与故障排除，系统性地讲解如何构建高质量的 Claude Skill。**强烈建议通读。**
>
> **[英文原版 PDF](./docs/The%20Complete%20Guide%20to%20Building%20Skills%20for%20Claude.pdf)** | **[中文版 PDF](./docs/The-Complete-Guide-to-Building-Skill-for-Claude.no_watermark.zh-CN.pdf)**

| 资源名称 | 描述 |
| :--- | :--- |
| **[用 Agent Skills 为 Agent 赋能](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)** | 📜 **Blog** - 官方博客，深入浅出地介绍了如何利用 Skills 应对真实世界的复杂任务。 |
| **[Agent Skills 开发者指南](https://platform.claude.com/docs/en/build-with-claude/skills-guide)** | 📘 **Guide** - 构建 Skills 的详细技术指南，包含从零开始的步骤。 |
| **[Agent Skills 编写最佳实践](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)** | 🌟 **Best Practices** - 提高 Skills 质量、鲁棒性和可复用性的官方建议。 |
| **[Agent Skills 参考文档](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)** | ⚙️ **API Reference** - 包含详细的技术参数、YAML 格式规范与 API 参考。 |
| **[使用 Claude Agent SDK 构建智能体](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)** | 🛠️ **SDK Tutorial** - 结合官方 SDK 进行开发的实战教程。 |

---

## 📦 开源 Skills 库 (Open Source Skills)

可以直接使用、参考或集成到项目中的 Skill 集合与代码库。

#### 🌟 官方推荐
| 项目 | ⭐ Stars | 简介 |
| :--- | ---: | :--- |
| [**anthropics/claude-plugins-official**](https://github.com/anthropics/claude-plugins-official) | ![GitHub Repo stars](https://badgen.net/github/stars/anthropics/claude-plugins-official) | Anthropic 官方运营的高质量 Claude Code 插件目录，集中发现与安装官方精选插件（含 Skills 打包分发）。 |
| [**anthropics/skills**](https://github.com/anthropics/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/anthropics/skills) | Anthropic 官方维护的 Agent Skills 公共仓库，理解标准实现的最佳参考，含多个通用 Skill 范例。 |
| [**anthropics/claude-cookbooks**](https://github.com/anthropics/claude-cookbooks/tree/main/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/anthropics/claude-cookbooks) | 官方 Cookbook 的 Skills 目录，提供可直接运行的端到端示例与教程，适合上手实践。 |

#### 🚀 社区框架
| 项目 | ⭐ Stars | 简介 |
| :--- | ---: | :--- |
| [**obra/superpowers**](https://github.com/obra/superpowers) | ![GitHub Repo stars](https://badgen.net/github/stars/obra/superpowers) | 2026 年最具影响力的社区 Skills 框架，已入选官方插件市场，提供一整套可组合的高级 Skill 与工作流。 |
| [**obra/superpowers-marketplace**](https://github.com/obra/superpowers-marketplace) | ![GitHub Repo stars](https://badgen.net/github/stars/obra/superpowers-marketplace) | Superpowers 配套的 Skills 市场，便于发现、安装与分享社区贡献的 Skills。 |
| [**ITW-Creative-Works/workkit**](https://github.com/ITW-Creative-Works/workkit) | ![GitHub Repo stars](https://badgen.net/github/stars/ITW-Creative-Works/workkit) | 把 GitHub Issues 变成开发流水线的 Claude Code 插件：每个 issue 按标签经过规格、构建、审查、QA、发布；worker 子代理写代码和测试，verifier 子代理盲审，测试不过不允许提交。含 9 个 `/workkit:*` Skills。 |
| [**sno-ai/sno-station-skills**](https://github.com/sno-ai/sno-station-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/sno-ai/sno-station-skills) | 让 Claude Code 与 Codex 组队干活的 **39** 个 Skills（Apache-2.0）：由另一个智能体在全新会话里评审、额度用完前写好交接让另一个智能体接手、每条验收项以真实运行为证、每晚复盘并由人批准改进。多数 Skill 依赖需另行安装的 `sno` 命令行。 |

#### 📚 大型 Skills 合集
| 项目 | ⭐ Stars | 简介 |
| :--- | ---: | :--- |
| [**phuryn/pm-skills**](https://github.com/phuryn/pm-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/phuryn/pm-skills) | 产品经理 Skills 市场：100+ 覆盖从需求发现、战略、执行到发布与增长的 Agent 技能、命令与插件。 |
| [**KKKKhazix/khazix-skills**](https://github.com/KKKKhazix/khazix-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/KKKKhazix/khazix-skills) | 「数字生命卡兹克」开源的中文 Skills 合集：leader（帮你定义目标）、neat-freak 洁癖、hv-analysis、khazix-writer 等，兼容 Claude Code / Codex。 |
| [**antfu/skills**](https://github.com/antfu/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/antfu/skills) | Anthony Fu 精选的 Agent Skills 合集，偏前端 / 开源工程实践。 |
| [**MengTo/Skills**](https://github.com/MengTo/Skills) | ![GitHub Repo stars](https://badgen.net/github/stars/MengTo/Skills) | Design+Code 作者 Meng To 面向设计师与 builder 的 Skills，适配 Codex / Claude / Cursor。 |
| [**BuilderIO/skills**](https://github.com/BuilderIO/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/BuilderIO/skills) | Builder.io 出品的小而可组合的编码 Agent 技能集，一条命令安装推荐技能。 |
| [**jakubkrehel/skills**](https://github.com/jakubkrehel/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/jakubkrehel/skills) | 界面设计技能集：UI、排版、色彩、无障碍、布局与产品文案，`better-interface` 一键做整体评审。 |
| [**larksuite/cli**](https://github.com/larksuite/cli) | ![GitHub Repo stars](https://badgen.net/github/stars/larksuite/cli) | 飞书 / Lark 官方 CLI，为人和 Agent 而建，覆盖文档、多维表格、消息、日历等核心业务对象，可作为 Skill 直接调用。 |
| [**mattpocock/skills**](https://github.com/mattpocock/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/mattpocock/skills) | TypeScript 知名教育者 Matt Pocock 个人 `.claude` 目录中的工程实战 Skills，小而易改、可组合、与模型无关，覆盖 `/tdd`、`/grill-me`、架构改进、领域建模、调试等软件工程基本功。 |
| [**addyosmani/agent-skills**](https://github.com/addyosmani/agent-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/addyosmani/agent-skills) | Addy Osmani 出品的「生产级」工程 Skills 合集，面向 AI 编程智能体，覆盖前端、性能、调试等高质量工程实践。 |
| [**vercel-labs/agent-skills**](https://github.com/vercel-labs/agent-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/vercel-labs/agent-skills) | Vercel 官方出品的 Agent Skills 合集，面向 Next.js、Vercel 平台与现代前端工程实践。 |
| [**alirezarezvani/claude-skills**](https://github.com/alirezarezvani/claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/alirezarezvani/claude-skills) | 社区最大规模合集之一，收录 **337** 个 skills / agent skills / 插件，含 30+ Agents、70+ 自定义命令。 |
| [**muratcankoylan/Agent-Skills-for-Context-Engineering**](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | ![GitHub Repo stars](https://badgen.net/github/stars/muratcankoylan/Agent-Skills-for-Context-Engineering) | 面向上下文工程（Context Engineering）与多智能体架构的 Agent Skills 合集，聚焦上下文管理与协作编排实践。 |
| [**Jeffallan/claude-skills**](https://github.com/Jeffallan/claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/Jeffallan/claude-skills) | 面向全栈开发者的 **66** 个专精 Skills，将 Claude Code 打造成全栈开发搭档。 |
| [**mrgoonie/claudekit-skills**](https://github.com/mrgoonie/claudekit-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/mrgoonie/claudekit-skills) | ClaudeKit.cc 出品的全套高质量 Skills 合集。 |
| [**simonw/claude-skills**](https://github.com/simonw/claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/simonw/claude-skills) | Simon Willison 整理的 `/mnt/skills` 目录真实内容，适合研究官方内置 Skill 的实现。 |
| [**mohitagw15856/pm-claude-skills**](https://github.com/mohitagw15856/pm-claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/mohitagw15856/pm-claude-skills) | 覆盖 17 个职业方向的 **167** 个专业级 Skills，主打产品 / 项目管理与办公效率。 |
| [**coleam00/second-brain-skills**](https://github.com/coleam00/second-brain-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/coleam00/second-brain-skills) | 将 Claude Code 变成「第二大脑」的合集，主打知识管理与个人信息检索。 |
| [**jezweb/claude-skills**](https://github.com/jezweb/claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/jezweb/claude-skills) | 面向 Claude Code CLI 的全栈开发 Skills，涵盖 Cloudflare、React、Tailwind v4。 |
| [**JasonColapietro/suede-creator-skills**](https://github.com/JasonColapietro/suede-creator-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/JasonColapietro/suede-creator-skills) | 面向 Claude Code 与 Codex 的 **67 个 MIT 开源 Skills**，覆盖多智能体编排、Codex 工作节点集群、代码审查与发布门禁、AI 评测、产品、设计和增长工作流。 |
| [**tronghieu/agent-skills**](https://github.com/tronghieu/agent-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/tronghieu/agent-skills) | 面向知识工作（而非编程）的 18 个 MIT 开源 Skills：设计思维、批判性思维、根因分析、市场调研、战略、数据分析、长文档精读、Diataxis 文档与幻灯片，附中文 README。 |
| [**yylo-dev/yylo-skills**](https://github.com/yylo-dev/yylo-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/yylo-dev/yylo-skills) | YYLO CLI / Ledger / Benchmark 使用的 8 个 MIT 开源 SKILL.md 技能包合集：Kanban 任务管理、任务规划与注册、产物归档、Wiki 知识库、工作流执行、Ralph 循环、项目理解与评测基准运行；一行命令安装（`npx skills add yylo-dev/yylo-skills`），兼容 Claude Code / Codex / Pi。 |

#### 🔬 垂直领域
| 项目 | ⭐ Stars | 简介 |
| :--- | ---: | :--- |
| [**tt-a1i/archify**](https://github.com/tt-a1i/archify) | ![GitHub Repo stars](https://badgen.net/github/stars/tt-a1i/archify) | 生成可验证的架构图 / 流程图 / 时序图 / 数据流图的 Skill，自包含 HTML 输出。 |
| [**earthtojake/text-to-cad**](https://github.com/earthtojake/text-to-cad) | ![GitHub Repo stars](https://badgen.net/github/stars/earthtojake/text-to-cad) | CAD / CAE / CAM 领域的 Agent Skills 库。 |
| [**nicobailon/visual-explainer**](https://github.com/nicobailon/visual-explainer) | ![GitHub Repo stars](https://badgen.net/github/stars/nicobailon/visual-explainer) | 把图表、diff 评审、计划审计、数据表等渲染成精美 HTML 页面或幻灯片的 Skill。 |
| [**kangarooking/cangjie-skill**](https://github.com/kangarooking/cangjie-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/kangarooking/cangjie-skill) | 「仓颉」：把书、长视频、播客等高价值内容蒸馏成可执行 Agent Skill 的中文项目。 |
| [**chuspeeism/dashi-ppt-skill**](https://github.com/chuspeeism/dashi-ppt-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/chuspeeism/dashi-ppt-skill) | 多视觉主题的浏览器可编辑演示文稿生成 Skill，可导出 HTML / PDF / PPTX。 |
| [**isjiamu/gzh-design-skill**](https://github.com/isjiamu/gzh-design-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/isjiamu/gzh-design-skill) | 把 Markdown 一键排成可直接粘进微信公众号编辑器的精致 HTML，6 套主题 + 主题生成器。 |
| [**Vincentwei1021/video-shotcraft**](https://github.com/Vincentwei1021/video-shotcraft) | ![GitHub Repo stars](https://badgen.net/github/stars/Vincentwei1021/video-shotcraft) | 面向 Claude Code / Codex 的 AI 视频 Skill：用 Remotion 做电影感产品视频，含 152 张分镜配方卡。 |
| [**krisyangdev/motionboard**](https://github.com/krisyangdev/motionboard) | ![GitHub Repo stars](https://badgen.net/github/stars/krisyangdev/motionboard) | 社区复刻 Apple / Linear 发布片的 38 种镜头，提供 HyperFrames 源码与 Skill，辅助 Claude Code / Codex 制作产品发布片；非品牌官方项目。 |
| [**petergyang/no-ai-slop**](https://github.com/petergyang/no-ai-slop) | ![GitHub Repo stars](https://badgen.net/github/stars/petergyang/no-ai-slop) | 去除写作中 20+ 种「AI 味」套路而不抹平个人语气。 |
| [**firecrawl/anydoc**](https://github.com/firecrawl/anydoc) | ![GitHub Repo stars](https://badgen.net/github/stars/firecrawl/anydoc) | Firecrawl 的 Rust 文档转 Markdown 库以 Skill 形式分发，让 Agent 读懂 Word / PPT / Excel / PDF / EPUB。 |
| [**microsoft/skill-recorder**](https://github.com/microsoft/skill-recorder) | ![GitHub Repo stars](https://badgen.net/github/stars/microsoft/skill-recorder) | 微软开源桌面应用：录一遍屏幕操作，用 Copilot CLI 自动生成可复用的 Skill。 |
| [**yzfly/awesome-dsh-skills**](https://github.com/yzfly/awesome-dsh-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/yzfly/awesome-dsh-skills) | DeepSeek Harness（dsh）技能 / 插件中文精选，自动收录并验证。 |
| [**K-Dense-AI/scientific-agent-skills**](https://github.com/K-Dense-AI/scientific-agent-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/K-Dense-AI/scientific-agent-skills) | **125+** 个科学研究类 Skills，专为科研设计，涵盖文献分析、数据处理等领域。 |
| [**calesthio/OpenMontage**](https://github.com/OpenMontageInc/OpenMontage) | ![GitHub Repo stars](https://badgen.net/github/stars/OpenMontageInc/OpenMontage) | 开源的 agentic 视频生产系统，内置 **500+** Agent Skills，覆盖剪辑、转场、字幕、调色等全流程视频创作。 |
| [**Orkas-AI/Orkas-VideoStudio**](https://github.com/Orkas-AI/Orkas-VideoStudio) | ![GitHub Repo stars](https://badgen.net/github/stars/Orkas-AI/Orkas-VideoStudio) | 本地优先的视频制作 Skills 与 CLI/MCP 工具包，支持策划、合成、剪辑、生成、字幕、渲染和质检。 |
| [**nowork-studio/NotFair**](https://github.com/nowork-studio/notfair-plugin) | ![GitHub Repo stars](https://badgen.net/github/stars/nowork-studio/notfair-plugin) | 开源营销增长 Skills，覆盖 SEO、GEO、Google Ads、Meta Ads 等投放场景。 |
| [**dominikmartn/nothing-design-skill**](https://github.com/dominikmartn/nothing-design-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/dominikmartn/nothing-design-skill) | 以 Nothing 设计语言（单色、点阵风）生成 UI 的 Skill。 |
| [**samber/cc-skills-golang**](https://github.com/samber/cc-skills-golang) | ![GitHub Repo stars](https://badgen.net/github/stars/samber/cc-skills-golang) | 一套实际可用的 Golang agentic skills 合集，面向 Go 工程实践。 |
| [**aaron-he-zhu/seo-geo-claude-skills**](https://github.com/aaron-he-zhu/seo-geo-claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/aaron-he-zhu/seo-geo-claude-skills) | 20 个 SEO 与 GEO（生成式引擎优化）Skills，兼容 35+ AI 智能体。 |
| [**tradermonty/claude-trading-skills**](https://github.com/tradermonty/claude-trading-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/tradermonty/claude-trading-skills) | 面向股票投资者与交易员的 Skills，提供市场分析、技术指标等能力。 |
| [**TLSRUF/ai-trader-team**](https://github.com/TLSRUF/ai-trader-team) | ![GitHub Repo stars](https://badgen.net/github/stars/TLSRUF/ai-trader-team) | 4 个视角（趋势/宏观/风险/资金面）子 Agent 并行分析并互相反驳的投资研究框架，分歧时明确判定为 Gray Zone 而非强行折中，关键计算走 Decimal 精确计算层。 |
| [**jherrodthomas/automotive-skills-suite**](https://github.com/jherrodthomas/automotive-skills-suite) | ![GitHub Repo stars](https://badgen.net/github/stars/jherrodthomas/automotive-skills-suite) | **100+** 个汽车工程领域 Skills，覆盖 ISO 26262 功能安全等专业场景。 |
| [**Sushegaad/Claude-Skills-Governance-Risk-and-Compliance**](https://github.com/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance) | ![GitHub Repo stars](https://badgen.net/github/stars/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance) | 治理、风险与合规（GRC）专家级 Skills，覆盖 ISO 27001、SOC 2、GDPR、HIPAA、NIST、EU AI Act 等数十种标准。 |
| [**jherrodthomas/robotics-skills-suite**](https://github.com/jherrodthomas/robotics-skills-suite) | ![GitHub Repo stars](https://badgen.net/github/stars/jherrodthomas/robotics-skills-suite) | **76** 个可审计的机器人领域 Skills，覆盖工业机器人、协作机器人、AMR、ROS2 与 IEC 62443 全生命周期。 |
| [**posit-dev/skills**](https://github.com/posit-dev/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/posit-dev/skills) | Posit（原 RStudio）官方出品的 Claude Skills 合集，面向 R 与数据科学。 |
| [**palkan/skills**](https://github.com/palkan/layered-rails-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/palkan/layered-rails-skills) | 基于《Layered Rails》一书提炼的 Rails 开发 Skills，作者为 Evil Martians 的 palkan。 |
| [**jamditis/claude-skills-journalism**](https://github.com/jamditis/claude-skills-journalism) | ![GitHub Repo stars](https://badgen.net/github/stars/jamditis/claude-skills-journalism) | 面向新闻、媒体与学术的 Skills：事实核查、FOIA 信息公开、数据新闻、学术写作等。 |
| [**klingai-tech/claude-plugin-cn**](https://github.com/klingai-tech/claude-plugin-cn) | ![GitHub Repo stars](https://badgen.net/github/stars/klingai-tech/claude-plugin-cn) | 可灵中国区官方 Claude 插件，含图像、视频与任务管理三个 Skills，通过 OAuth 连接远程 MCP；生成消耗可灵积分。 |
| [**Pluviobyte/video-production-skills**](https://github.com/Pluviobyte/video-production-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/Pluviobyte/video-production-skills) | 可复用的 AI 视频制作技能库，覆盖创作、复刻、运动设计、片头与 QA 全流程。 |
| [**iart-ai/motion-skills**](https://github.com/iart-ai/motion-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/iart-ai/motion-skills) | 50 个开源 skill，教 AI 编码智能体制作动态图形、动画与视频——动态排版、数据可视化、讲解动画、短视频、WebGL、Manim，打包成 14 个可安装包（由动态智能体 iart.ai 出品）。 |
| [**haowjy/creative-writing-skills**](https://github.com/haowjy/creative-writing-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/haowjy/creative-writing-skills) | 专注创意写作的 Claude skills 合集。 |
| [**lucasbabur/jp-essay**](https://github.com/lucasbabur/jp-essay) | ![GitHub Repo stars](https://badgen.net/github/stars/lucasbabur/jp-essay) | 面向 Claude Code 的英语 / 葡萄牙语文章写作 Skills，覆盖研究、提纲、修改与基于来源的事实核查，包含 Python 流程检查；需 uv 及上游完整安装。 |
| [**ahmedasmar/devops-claude-skills**](https://github.com/ahmedasmar/devops-claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/ahmedasmar/devops-claude-skills) | 面向 DevOps 工作流的 Claude Code Skills 市场。 |
| [**gamedev-skills/awesome-gamedev-agent-skills**](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/gamedev-skills/awesome-gamedev-agent-skills) | **66** 个游戏开发 Agent Skills + 主路由（自动按引擎/任务加载对应技能），版本锁定、可移植的 SKILL.md 格式，跨 Claude Code/Cursor/Codex/Copilot/Gemini CLI，覆盖 Godot、Unity、Unreal 与 Web。 |
| [**NVIDIA-BioNeMo/bionemo-agent-toolkit**](https://github.com/NVIDIA-BioNeMo/bionemo-agent-toolkit) | ![GitHub Repo stars](https://badgen.net/github/stars/NVIDIA-BioNeMo/bionemo-agent-toolkit) | NVIDIA 官方出品，用 BioNeMo skills 把任意智能体变成生命科学专家。 |
| [**shreyashankar/error-discovery-skill**](https://github.com/ai-evals-course/evals-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/ai-evals-course/evals-skills) | 面向 AI 智能体的交互式错误分析 Skill：研究 LLM trace 数据集、构建审查 UI、监控标注、归类失败模式并提出新样本。 |
| [**yzfly/awesome-design-html**](https://github.com/yzfly/awesome-design-html) | ![GitHub Repo stars](https://badgen.net/github/stars/yzfly/awesome-design-html) | **115** 个品牌主题 HTML 设计（93 网页 + 22 iOS，含 20 个中国品牌）打包成的 Claude Code skill，一行安装后直接对话「做一个飞书风的页面」（本仓库维护者 [@yzfly](https://github.com/yzfly) 出品）。 |
| [**saidsurucu/trdizin-skill**](https://github.com/saidsurucu/trdizin-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/saidsurucu/trdizin-skill) | 检索土耳其学术库 TR Dizin（trdizin.gov.tr）的 Agent Skill：通过开放 JSON API 查论文/期刊/作者/机构，支持高级字段检索、引文与 PDF 转文本，无需浏览器、登录或 API key。 |
| [**Vladimir-Human/ru-marketplace-mcp**](https://github.com/Vladimir-Human/ru-marketplace-mcp) | ![GitHub Repo stars](https://badgen.net/github/stars/Vladimir-Human/ru-marketplace-mcp) | 覆盖俄罗斯与中国 **12** 大电商及分类信息平台（Wildberries、Ozon、Yandex Market、Detsky Mir、Avito、速卖通 AliExpress、淘宝 Taobao、Megamarket、Lamoda、DNS、Citilink、Cian 房产）的 **15** 个 Agent Skills 与只读 MCP 工具：商品搜索、详情卡片、卖家信息、评论与一键跨平台比价，无需 API key。 |
| [**vaibhavarora14/job-application-agent**](https://github.com/vaibhavarora14/job-application-agent) | ![GitHub Repo stars](https://badgen.net/github/stars/vaibhavarora14/job-application-agent) | 隐私优先的求职 Agent Skill：只用可核实的简历事实、本机 OS 密钥环存个人资料、提交前需确认并记台账；兼容 Claude Code / Cursor / Codex / OpenClaw。 |
| [**kasovy/neverapply-mcp**](https://github.com/kasovy/neverapply-mcp) | ![GitHub Repo stars](https://badgen.net/github/stars/kasovy/neverapply-mcp) | NeverApply 求职插件：3 个 Agent Skills（find-jobs / apply-to-jobs / track-applications）+ 托管 MCP server（OAuth 登录），在 Claude Code / Cursor / Gemini CLI 中搜索匹配职位、定制简历、回答筛选问题，并在你确认后投递；插件代码为 MIT 许可，托管服务另需账号并受服务条款约束。 |
| [**xiaoyu607/automated-intermediary**](https://github.com/xiaoyu607/automated-intermediary) | ![GitHub Repo stars](https://badgen.net/github/stars/xiaoyu607/automated-intermediary) | 面向中国大陆申请人的 Codex 签证准备 Skill：核验官方规则、交叉检查材料并设置关键动作确认；按签证路径验证的测试版，附虚构案例，尚无真实申请闭环（MIT）。 |
| [**vostride/agent-qa**](https://github.com/vostride/agent-qa) | ![GitHub Repo stars](https://badgen.net/github/stars/vostride/agent-qa) | 用自然语言编写并运行 Web / Android / iOS 回归测试的 QA harness，随包提供编写、失败归因与修复三个 Skill，并带 CLI 与 MCP server；源码可用许可证 FSL-1.1-ALv2 |
| [**Jeffallan/writing-with-agents**](https://github.com/Jeffallan/writing-with-agents) | ![GitHub Repo stars](https://badgen.net/github/stars/Jeffallan/writing-with-agents) | 按 Betty Flowers「疯子、建筑师、木匠、法官」写作法拆分写作流程的 Claude Code 插件：**10** 个 Skills，主线按发散素材、选结构、定大纲、写初稿、审校五步走，每一步写明由 AI 还是作者主导，另含 SEO 写作、质量评分与多篇选题规划。 |
| [**hlibsuslov/telegram-bot-ui**](https://github.com/hlibsuslov/telegram-bot-ui) | ![GitHub Repo stars](https://badgen.net/github/stars/hlibsuslov/telegram-bot-ui) | 让 Telegram 机器人看起来、用起来都像真正产品的 UI/UX Skill：消息文案、键盘与按钮、导航、可「停止」的流式 AI 回复、HTML 小组件与 Premium 表情；还能审查现有机器人的界面，附离线 Bot API 目录，随每次 Bot API 更新同步。兼容 Claude Code / Codex / Cursor / Gemini CLI / Copilot（MIT）。 |
| [**questionpunk/research-skills**](https://github.com/questionpunk/research-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/questionpunk/research-skills) | 面向问卷调研的 **22** 个 Agent Skills：发问卷前检查题目偏差、估算样本量，收回数据后做价格敏感度测试（Van Westendorp）、MaxDiff、NPS 与交叉表分析；计算交给带测试的 Python 脚本，无需注册账号（MIT）。 |
| [**Akii SEO & AI Search Optimizer**](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer) | ![GitHub Repo stars](https://badgen.net/github/stars/akii-technologies-ltd/akii-seo-ai-search-optimizer) | MIT 开源 Claude Code 插件，可检查网站的可抓取性、索引、结构化数据和失效链接，并审计 AI 搜索可见性。 |

#### 🛠️ 生态集成
| 项目 | ⭐ Stars | 简介 |
| :--- | ---: | :--- |
| [**googleworkspace/cli**](https://github.com/googleworkspace/cli) | ![GitHub Repo stars](https://badgen.net/github/stars/googleworkspace/cli) | Google Workspace 官方 CLI（`gws`），统一访问 Drive/Gmail/Calendar/Sheets/Docs/Chat 等 API；内置 **100+ Agent Skills（`SKILL.md`）**，覆盖每个 API 及常用工作流与 50 个精选配方，让 LLM 无需自定义工具即可操作 Workspace。 |
| [**kepano/obsidian-skills**](https://github.com/obsidianmd/obsidian-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/obsidianmd/obsidian-skills) | Obsidian 作者 [@kepano](https://github.com/kepano) 出品，让智能体通过 Obsidian CLI 与开放文件格式操作笔记库的 Skills 合集。 |
| [**SynaLinks/synalinks-skills**](https://github.com/SynaLinks/synalinks-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/SynaLinks/synalinks-skills) | 专为 **Synalinks** 生态系统设计的 Claude Skills 集合，展示特定框架下的应用。 |
| [**google/skills**](https://github.com/google/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/google/skills) | Google 官方出品的 Agent Skills 库，覆盖 Google 产品与技术栈（遵循 SKILL.md 开放标准，兼容 Claude Code / Codex / Gemini CLI / Cursor）。 |
| [**huggingface/skills**](https://github.com/huggingface/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/huggingface/skills) | Hugging Face 官方 Skills，把 HF 生态（模型、数据集、Spaces、推理）能力直接赋予智能体。 |
| [**microsoft/skills**](https://github.com/microsoft/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/microsoft/skills) | 微软官方出品，为各 SDK 提供 Skills、MCP server、Custom Agents 与 Agents.md，用于「接地」编码智能体。 |
| [**expo/skills**](https://github.com/expo/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/expo/skills) | Expo 官方 Skills 合集，面向 Expo / React Native 项目与 Expo Application Services 开发。 |
| [**cloudflare/skills**](https://github.com/cloudflare/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/cloudflare/skills) | Cloudflare 官方出品，教智能体在 Cloudflare 平台（Workers/KV/R2/D1 等）上构建应用的 Skills。 |
| [**getsentry/skills**](https://github.com/getsentry/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/getsentry/skills) | Sentry 团队日常开发所用的官方 Agent Skills 合集。 |
| [**google-labs-code/stitch-skills**](https://github.com/google-labs-code/stitch-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/google-labs-code/stitch-skills) | Google Labs 官方出品，配合 Stitch MCP server 使用的 Agent Skills 库，遵循 Agent Skills 开放标准，兼容 Antigravity / Gemini CLI / Claude Code / Cursor 等编码智能体。 |
| [**vanshyadav1408/Omentir**](https://github.com/vanshyadav1408/Omentir/tree/main/plugins/omentir/skills/linkedin-outreach) | ![GitHub Repo stars](https://badgen.net/github/stars/vanshyadav1408/Omentir) | Omentir 官方出品的 `linkedin-outreach` Skill：通过 Omentir MCP 服务器做 LinkedIn 获客与外联，查找并评估潜在客户、起草消息、查看外联活动。默认只做调研和草稿，用户要求时才发送，智能体全程不登录 LinkedIn。 |
| [**voygr-tech/placecall**](https://github.com/voygr-tech/placecall) | ![GitHub Repo stars](https://badgen.net/github/stars/voygr-tech/placecall) | PlaceCall 官方出品的 Agent Skill 与远程 MCP 服务器：让智能体给美国商家拨打真实电话（订位、预约、询价），自动应对 IVR 语音菜单、等待与转接，返回结构化结果与通话文字记录；另含 Claude Code / Codex / Cursor 插件，付费 API，提供试用额度，具体限制见服务说明。 |
| [**Omega-JS-Stack/omega**](https://github.com/omegajs-dev/omega/tree/main/agent-plugins/claude) | ![GitHub Repo stars](https://badgen.net/github/stars/omegajs-dev/omega) | Omega 框架（一个项目、一个配置文件同时交付网站、后端、桌面应用和浏览器扩展）的 Claude Code 插件：14 个 `omega:*` Skills，覆盖 web、backend、desktop、extension、seo、analytics、accessibility 等，与框架代码同仓发布、随版本对齐。 |
| [**wavegrain/wavegrain-mcp**](https://github.com/wavegrain/wavegrain-mcp) | ![GitHub Repo stars](https://badgen.net/github/stars/wavegrain/wavegrain-mcp) | Wavegrain 官方出品的 Agent Skill 与托管 MCP 服务器（OAuth，注册名 `com.wavegrain/mcp`）：为品牌自动生成精选的 TikTok 图文轮播和 Instagram 轮播图，按品牌语气撰写文案，并替你排期和发布。 |
| [**heygen-com/hyperframes**](https://github.com/heygen-com/hyperframes) | ![GitHub Repo stars](https://badgen.net/github/stars/heygen-com/hyperframes) | HeyGen 官方开源 AI 视频编辑器（Apache 2.0）：用 Claude Code / Codex / Cursor / Gemini CLI 制作讲解视频、动态图形，给自己的素材加字幕、复刻任意视频；已渲染 5000 万+ 视频，已收录于 OpenAI 插件目录和 Claude 连接器目录；9 个官方 Skills、约 450 个现成组件、可迁移 Remotion 项目，HTML + GSAP 经无头 Chrome + FFmpeg 确定性渲染为 MP4；另有支持 Mac / Windows / Linux 的 HyperFrames Studio 桌面应用（有免费套餐）。 |
| [**kitedotnew/kite-agent-plugins**](https://github.com/kitedotnew/kite-agent-plugins/tree/main/plugins/kite/skills/kite) | ![GitHub Repo stars](https://badgen.net/github/stars/kitedotnew/kite-agent-plugins) | Kite（[kite.new](https://kite.new)）官方出品的 `kite` 设计 Skill 与托管 MCP 服务器（`https://kite.new/api/mcp`，OAuth 登录）：让 Claude Code、Codex、Cursor 在团队共享的设计文件里绘制真实可编辑的图层（画板、文本、组件、自动布局），可复制到 Figma 或导出 HTML / React / Tailwind；有免费版。 |
| [**ateymoori/oh-my-android**](https://github.com/ateymoori/oh-my-android) | ![GitHub Repo stars](https://badgen.net/github/stars/ateymoori/oh-my-android) | macOS 原生（SwiftUI）Android 模拟器控制面板，免费开源（MIT）：一键切换深色模式、字体缩放、RTL/语言、TalkBack、网络限速、GPS 模拟，并带 dp 单位 Layout Inspector；内置 stdio MCP server（18 个工具）和 `android-ui-check` Skill，让 Claude Code、Codex、Cursor 能查看并操作模拟器。 |
| [**LogBrewCo/skills**](https://github.com/LogBrewCo/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/LogBrewCo/skills) | LogBrew 官方出品的 4 个 Agent Skills 与托管 MCP 服务器（OAuth）：排查线上错误（读取堆栈、首次出现的版本，以及首个事件前后的日志和链路），为应用接入错误监控，查看产品分析，发布后对比新旧版本。兼容 Claude Code / Codex / Cursor / Gemini CLI / Antigravity。 |
| [**buddy/buddy-plugin**](https://github.com/buddy/buddy-plugin) | ![GitHub Repo stars](https://badgen.net/github/stars/buddy/buddy-plugin) | Buddy.Works 官方出品的 Claude Code 插件与 `buddy` Skill：让编码智能体通过 Buddy CLI（`bdy`）部署应用、管理沙盒（Sandboxes）、发布制品、开放本地服务隧道、绑定域名，并运行流水线和审查 PR。`npx skills add buddy/buddy-plugin` 可为其他兼容智能体单独安装该 Skill。 |
| [**mailtrap/mailtrap-skills**](https://github.com/mailtrap/mailtrap-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/mailtrap/mailtrap-skills) | Mailtrap 官方出品的 Agent Skills 合集（8 个 Skill，遵循 SKILL.md 开放标准）：通过 Email API 或 SMTP 发送事务与批量邮件，管理邮件模板、联系人与发信域名，接收入站邮件，并可将 SendGrid、Mailgun 等平台的模板迁移到 Mailtrap；也可作为 Agent Plugin 安装，同时加载 Mailtrap MCP 服务器。 |

---

## ⭐ 明星单项 Skills (Featured Standalone Skills)

GitHub 上 Star 数最高、最具话题度的单一用途 Skill。它们大多只做一件事，却把这件事做到极致，是学习「一个好 Skill 该长什么样」的绝佳范例。

| 项目 | ⭐ Stars | 简介 |
| :--- | ---: | :--- |
| [**multica-ai/andrej-karpathy-skills**](https://github.com/multica-ai/andrej-karpathy-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/multica-ai/andrej-karpathy-skills) | **Star 数最高的单项 Skill（单个 `CLAUDE.md` 文件）**，由华人开发者 **Forrest Chang** 维护，提炼 Andrej Karpathy 的编程理念以改善 Claude Code 行为。中文版见 [LearnPrompt/andrej-karpathy-skills](https://github.com/LearnPrompt/andrej-karpathy-skills)。 |
| [**JuliusBrussee/caveman**](https://github.com/JuliusBrussee/caveman) | ![GitHub Repo stars](https://badgen.net/github/stars/JuliusBrussee/caveman) | *"why use many token when few token do trick"*——通过精简表达大幅削减 token 消耗。 |
| [**mvanhorn/last30days-skill**](https://github.com/mvanhorn/last30days-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/mvanhorn/last30days-skill) | 跨 Reddit / X / YouTube / Hacker News 等平台检索近 30 天动态，汇总成一份综合摘要。 |
| [**OthmanAdi/planning-with-files**](https://github.com/OthmanAdi/planning-with-files) | ![GitHub Repo stars](https://badgen.net/github/stars/OthmanAdi/planning-with-files) | Manus 风格「持久化 Markdown 规划」，让 Claude 把任务计划落盘成文件，长任务不丢上下文。 |
| [**TerminallyLazy/Tree-Ring-Memory**](https://github.com/TerminallyLazy/Tree-Ring-Memory/tree/main/skills/tree-ring-memory) | ![GitHub Repo stars](https://badgen.net/github/stars/TerminallyLazy/Tree-Ring-Memory) | 本地优先的 Agent 记忆生命周期 Skill；指导持久回忆、遗忘、审计、证据记录与 Rust CLI 使用。 |
| [**blader/humanizer**](https://github.com/blader/humanizer) | ![GitHub Repo stars](https://badgen.net/github/stars/blader/humanizer) | 去除文本中「AI 味」痕迹，让 Claude 生成的文字更自然、更像人写的。 |
| [**Aboudjem/humanizer-skill**](https://github.com/Aboudjem/humanizer-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/Aboudjem/humanizer-skill) | 专治「英文」写作里的 AI 味：53 个模式、5 种语气、0-100 AI 痕迹评分，detect/rewrite/edit 三种模式，另附零依赖度量 CLI 与 CI 质量门。为写英文 README / 文档 / 论文的中文开发者设计，与 op7418/Humanizer-zh（中文向）互补。 |
| [**op7418/guizang-ppt-skill**](https://github.com/op7418/guizang-ppt-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/op7418/guizang-ppt-skill) | 归藏（op7418）出品，生成精美 HTML 幻灯片的 Agent Skill：内置杂志风与瑞士风排版、配图提示词、社交封面，以及 WebGL / 低功耗演示运行时。 |
| [**nidhinjs/prompt-master**](https://github.com/nidhinjs/prompt-master) | ![GitHub Repo stars](https://badgen.net/github/stars/nidhinjs/prompt-master) | 为任意 AI 工具自动撰写精准提示词，零 token 调用外部 API。 |
| [**SawyerHood/dev-browser**](https://github.com/SawyerHood/dev-browser) | ![GitHub Repo stars](https://badgen.net/github/stars/SawyerHood/dev-browser) | 赋予智能体使用网页浏览器的能力，让 Claude 真正「上网」操作。 |
| [**uditgoenka/autoresearch**](https://github.com/uditgoenka/autoresearch) | ![GitHub Repo stars](https://badgen.net/github/stars/uditgoenka/autoresearch) | 受 Karpathy autoresearch 启发的 Claude 自主研究 Skill：以「修改 → 验证 → 保留 / 丢弃 → 循环」的目标驱动迭代，让 Claude Code 自动收敛到目标。 |
| [**zarazhangrui/codebase-to-course**](https://github.com/zarazhangrui/codebase-to-course) | ![GitHub Repo stars](https://badgen.net/github/stars/zarazhangrui/codebase-to-course) | 将任意代码库转化为精美、可交互的教程，适合技术布道与上手文档。 |
| [**virgiliojr94/book-to-skill**](https://github.com/virgiliojr94/book-to-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/virgiliojr94/book-to-skill) | 把任意技术书籍 PDF 转化为可学习、可引用的 Claude Code skill。 |
| [**lackeyjb/playwright-skill**](https://github.com/lackeyjb/playwright-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/lackeyjb/playwright-skill) | 基于 Playwright 的浏览器自动化 Skill，模型可按需自动调用完成网页操作。 |
| [**plannotator/effective-html**](https://github.com/plannotator/effective-html) | ![GitHub Repo stars](https://badgen.net/github/stars/plannotator/effective-html) | 用于生成优雅简洁的 HTML 计划、架构图等的 Agent Skill。 |
| [**dgreenheck/webgpu-claude-skill**](https://github.com/dgreenheck/webgpu-claude-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/dgreenheck/webgpu-claude-skill) | 用于 Three.js + WebGPU 应用开发的 Skill。 |
| [**majidmanzarpour/threejs-game-skills**](https://github.com/majidmanzarpour/threejs-game-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/majidmanzarpour/threejs-game-skills) | 构建可玩、精致的 Three.js 浏览器游戏的 Agent skills，覆盖玩法、画质、UI、QA 及可选的 AI 生成 3D/图像/音频资产。 |
| [**tryproduck/produck-skills**](https://github.com/tryproduck/produck-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/tryproduck/produck-skills) | 帮你打造用户喜爱产品的 Agent skills，沉淀产品方法论。 |
| [**zarazhangrui/youtube-to-ebook**](https://github.com/zarazhangrui/youtube-to-ebook) | ![GitHub Repo stars](https://badgen.net/github/stars/zarazhangrui/youtube-to-ebook) | 把喜欢频道的 YouTube 字幕定期转成 EPUB 电子书并投递到邮箱。 |
| [**mrtooher/fable-mode**](https://github.com/mrtooher/fable-mode) | ![GitHub Repo stars](https://badgen.net/github/stars/mrtooher/fable-mode) | 激活 Fable 式 agentic 行为的 Claude Skill：显式多阶段规划、子 agent 委派与自我验证。 |
| [**Gabberflast/academic-pptx-skill**](https://github.com/Gabberflast/academic-pptx-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/Gabberflast/academic-pptx-skill) | 生成学术演示文稿（会议演讲、研讨、答辩、基金汇报），强制行动式标题、论证结构与引用规范。 |
| [**aiwithremy/claude-skills-llm-council**](https://github.com/aiwithremy/claude-skills-llm-council) | ![GitHub Repo stars](https://badgen.net/github/stars/aiwithremy/claude-skills-llm-council) | 「LLM 议会」：让你的决策经过 5 位 AI 顾问的同行评审后再给出结论。 |
| [**alonw0/web-asset-generator**](https://github.com/alonw0/web-asset-generator) | ![GitHub Repo stars](https://badgen.net/github/stars/alonw0/web-asset-generator) | 从 logo、文字或 emoji 生成 favicon、App 图标与社交媒体配图，支持框架自动集成。 |
| [**coffeefuelbump/csv-data-summarizer-claude-skill**](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/coffeefuelbump/csv-data-summarizer-claude-skill) | 上传 CSV 自动用 pandas 生成统计摘要、检测缺失值并产出可视化。 |
| [**ItsssssJack/power-design**](https://github.com/ItsssssJack/power-design) | ![GitHub Repo stars](https://badgen.net/github/stars/ItsssssJack/power-design) | 让幻灯片「不像 AI 做的」：品牌 DNA × 20 条设计原则的演示设计 Skill。 |
| [**zippoxer/subtask**](https://github.com/zippoxer/subtask) | ![GitHub Repo stars](https://badgen.net/github/stars/zippoxer/subtask) | 在独立 Git worktree 中调度子智能体并行完成任务的 Skill。 |
| [**keli-wen/agentic-harness-patterns-skill**](https://github.com/keli-wen/agentic-harness-patterns-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/keli-wen/agentic-harness-patterns-skill) | harness 工程 Agent Skill：记忆、权限、上下文工程与多 agent 协调，从 Claude Code 提炼，中英双语。 |
| [**cclank/lanshu-animated-architecture-diagram**](https://github.com/cclank/lanshu-animated-architecture-diagram) | ![GitHub Repo stars](https://badgen.net/github/stars/cclank/lanshu-animated-architecture-diagram) | 「岚叔」生成高质量手绘风格动态架构图的 Codex skill：由 JSON spec 一键产出可编辑 Excalidraw、静态 PNG 与真正动起来的 GIF，专为文章讲解、系统架构与流程图设计（黑底手绘技术风）。 |
| [**Johell1NS/browser-search**](https://github.com/Johell1NS/browser-search) | ![GitHub Repo stars](https://badgen.net/github/stars/Johell1NS/browser-search) | 面向 AI 智能体的搜索浏览 Skill：用 SearXNG 联网搜索、Camofox 浏览、CloakBrowser 绕过防护，设计上抗幻觉，自托管、免费、不限量。 |
| [**chrisvoncsefalvay/claude-d3js-skill**](https://github.com/chrisvoncsefalvay/claude-d3js-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/chrisvoncsefalvay/claude-d3js-skill) | 专注 d3.js 数据可视化开发的 Skill。 |
| [**blader/theorist**](https://github.com/blader/theorist) | ![GitHub Repo stars](https://badgen.net/github/stars/blader/theorist) | 由 humanizer 作者出品，为每个仓库维护一份「运行理论（operating theory）」文档的 Codex/Claude skill。 |
| [**csthink/dashmotion**](https://github.com/csthink/dashmotion) | ![GitHub Repo stars](https://badgen.net/github/stars/csthink/dashmotion) | 由纯英文或 Mermaid 生成动画技术图的 Claude skill，输出自包含 HTML/SVG。 |
| [**scottstts/Threejs-Awesome-Graphics-Agent-Skills**](https://github.com/scottstts/Threejs-Awesome-Graphics-Agent-Skills) | ![GitHub Repo stars](https://badgen.net/github/stars/scottstts/Threejs-Awesome-Graphics-Agent-Skills) | 为场景与游戏生成出色图形的 three.js agent skill，专注画面表现力。 |
| [**alpacahq/alpaca-skills**](https://github.com/alpacahq/alpaca-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/alpacahq/alpaca-skills) | Alpaca 官方出品的交易 API 与券商 API agent skill，提供即插即用的 `SKILL.md`，供 AI 编程助手直接调用。 |
| [**gaasher/Agent-Loop-Skills**](https://github.com/gaasher/Agent-Loop-Skills) | ![GitHub Repo stars](https://badgen.net/github/stars/gaasher/Agent-Loop-Skills) | 即插即用的 agentic loop 合集（自主研究、科学写作、数据分析、代码/SQL/prompt 优化、红队），验证门控，原生支持 Claude Code 并可移植到 Codex、Cursor 等。 |
| [**Polaris-Aeterna/loom-notes**](https://github.com/Polaris-Aeterna/loom-notes) | ![GitHub Repo stars](https://badgen.net/github/stars/Polaris-Aeterna/loom-notes) | 精美的 XeLaTeX 文档类 + Claude Skill，把内容生成「填空式」主动回忆学习笔记——边读边填，靠主动回忆把知识记牢。 |
| [**threerocks/hand-drawn-styles**](https://github.com/threerocks/hand-drawn-styles) | ![GitHub Repo stars](https://badgen.net/github/stars/threerocks/hand-drawn-styles) | Claude Code 手绘画风 Skill：把内容套进内置手绘配方，产出可直接复制的生图提示词，内置儿童涂色 / 极简线条 / 蜡笔童涂 / 吉卜力 / 小豆人涂鸦等 5 种已验证画风（附示例图）。 |
| [**diskd-ai/codespaces**](https://github.com/diskd-ai/codespaces) | ![GitHub Repo stars](https://badgen.net/github/stars/diskd-ai/codespaces) | 用 tree-sitter 为代码库构建可查询「信念图」（模块、边界、依赖、实体）的 agent skill，支持架构发现、影响半径分析、分层违规检查与跨 Python/TypeScript 的调用/数据流追踪。 |
| [**sidan93/claude-eng-loop**](https://github.com/sidan93/claude-eng-loop) | ![GitHub Repo stars](https://badgen.net/github/stars/sidan93/claude-eng-loop) | 「工程循环」CLAUDE.md 工作流模板，把 AI 编码智能体变成结构化工程师：从任务接入到目标验证的 9 阶段流程，含执行模式、逃生舱与项目上下文脚手架，适配任意工具链（Claude Code、MCP、Superpowers）。 |
| [**johnisanerd/claude-skill-find-hiring-manager**](https://github.com/johnisanerd/claude-skill-find-hiring-manager) | ![GitHub Repo stars](https://badgen.net/github/stars/johnisanerd/claude-skill-find-hiring-manager) | 求职用 agent skill：输入一个职位链接，找出招聘经理、招聘专员和可请求内推的人，每人附在职证据，并起草联系消息。基于 Apify Actor，需 Apify 账号。 |
| [**google/elephant-goldfish-model**](https://github.com/google/elephant-goldfish-model) | ![GitHub Repo stars](https://badgen.net/github/stars/google/elephant-goldfish-model) | Google 开源的设计与评审插件（Elephant–Goldfish Model）：「大象」掌握项目上下文起草规格文档，「金鱼」评审者不带前文对话、只看草稿与引用资料，专门揪出未写明的假设；支持 Claude Code、Codex、Antigravity。 |
| [**heydamir/unslop**](https://github.com/heydamir/unslop) | ![GitHub Repo stars](https://badgen.net/github/stars/heydamir/unslop) | 把 vibe coding 出来、一看就是 AI 生成的界面（紫色渐变、玻璃拟态等）改造成有个性的设计：先找出「AI 味」再逐项重做；支持 Claude Code、Codex、Antigravity。 |
| [**t3dotgg/tstack**](https://github.com/t3dotgg/tstack) | ![GitHub Repo stars](https://badgen.net/github/stars/t3dotgg/tstack) | Theo（t3.gg）日常使用的 Agent Skills 合集：full-send 自动验证并合并 PR、council 让三家不同厂商的模型互评直到一致、file-pr、takeover 等，适用于 Claude Code 与 Codex。 |
| [**JuneYaooo/rea-video**](https://github.com/JuneYaooo/rea-video) | ![GitHub Repo stars](https://badgen.net/github/stars/JuneYaooo/rea-video) | 逐镜头逆向任意视频：判断每个镜头是实拍、AI 生成还是代码制作，并给出复刻方法；结果写成开放的 VIDEO.md 格式，同时输出 HTML / PDF 报告。需 ffmpeg 与 Python 3.10+。 |
| [**kaankiziltug/logo-design-skill**](https://github.com/kaankiziltug/logo-design-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/kaankiziltug/logo-design-skill) | 让 Agent 按专业流程做 Logo：从需求访谈、构形与视觉校正到 SVG 交付与品牌规范，附 1,400+ 个按类型标注的真实 SVG Logo 参考库和无依赖的 Python 检测工具（16px 测试、单色、反白等）。 |
| [**elvarofficial/teardown**](https://github.com/elvarofficial/teardown) | ![GitHub Repo stars](https://badgen.net/github/stars/elvarofficial/teardown) | 问「某台机器是怎么工作的」，Claude 把它做成一个可离线打开的 3D 交互模拟页面：机器在中间运转，周围面板显示真实参数，可逐个拆开部件查看。 |
| [**patch-gg/pixelfx**](https://github.com/patch-gg/pixelfx) | ![GitHub Repo stars](https://badgen.net/github/stars/patch-gg/pixelfx) | 244 个用代码写成的像素特效与动画（火焰、爆炸、魔法、天气、UI 等），可在线预览、换色、导出精灵表，并附一个按像素画师流程「起稿–渲染–观察–精修」制作新特效的 Claude Code Skill。 |
| [**tubeagentkit/youtube-transcript-skills**](https://github.com/tubeagentkit/youtube-transcript-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/tubeagentkit/youtube-transcript-skills) | 获取带时间戳的 YouTube 字幕，搜索 YouTube 并浏览频道与播放列表；可用于 Claude Code、Cursor 和 Codex。 |
| [**AnnenkovLabs/dopamine-talk**](https://github.com/AnnenkovLabs/dopamine-talk) | ![GitHub Repo stars](https://badgen.net/github/stars/AnnenkovLabs/dopamine-talk) | 开源 MIT 的 Agent Skills 套件（`dopamine-talk` / `dopamine-changelog` / `dopamine-readme`），去除编程智能体回复中的路径复述、免责套话、模板注水与多余审查关卡；原生英俄双语、零依赖，支持 Claude Code、Codex、Cursor、Antigravity、Gemini CLI 等 20+ 平台。 |

---

## 🔒 安全与逆向 (Security & Reverse Engineering)

面向安全研究、渗透测试、漏洞挖掘与逆向工程的 Skills。请仅在获得授权的合法测试与研究场景下使用。

| 项目 | ⭐ Stars | 简介 |
| :--- | ---: | :--- |
| [**mukul975/Anthropic-Cybersecurity-Skills**](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | ![GitHub Repo stars](https://badgen.net/github/stars/mukul975/Anthropic-Cybersecurity-Skills) | 号称最大的开源网络安全 Skills 库，**817** 个生产级技能覆盖 29 个安全领域（云安全、威胁狩猎、Web 安全、数字取证、红队等），全部映射 MITRE ATT&CK、NIST CSF 等六大框架（社区项目，非官方）。 |
| [**SimoneAvogadro/android-reverse-engineering-skill**](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/SimoneAvogadro/android-reverse-engineering-skill) | 辅助 Android App 逆向工程的 Claude Code skill。 |
| [**trailofbits/skills**](https://github.com/trailofbits/skills) | ![GitHub Repo stars](https://badgen.net/github/stars/trailofbits/skills) | 知名安全公司 **Trail of Bits** 出品，面向安全研究、漏洞检测的 Skills 合集。 |
| [**NVIDIA/SkillSpector**](https://github.com/NVIDIA/SkillSpector) | ![GitHub Repo stars](https://badgen.net/github/stars/NVIDIA/SkillSpector) | NVIDIA 出品的 Agent Skills 安全扫描器，检测 Skills 中的漏洞、恶意模式与安全风险。 |
| [**SnailSploit/Claude-Red**](https://github.com/SnailSploit/Claude-Red) | ![GitHub Repo stars](https://badgen.net/github/stars/SnailSploit/Claude-Red) | 面向红队 / 攻击性安全的精选 Skill 库。 |
| [**elementalsouls/Claude-BugHunter**](https://github.com/elementalsouls/Claude-BugHunter) | ![GitHub Repo stars](https://badgen.net/github/stars/elementalsouls/Claude-BugHunter) | 用于漏洞挖掘与外部红队作业的 Skill bundle，含 71+ 模块。 |
| [**elementalsouls/Claude-OSINT**](https://github.com/elementalsouls/Claude-OSINT) | ![GitHub Repo stars](https://badgen.net/github/stars/elementalsouls/Claude-OSINT) | 两个配套的 OSINT 情报搜集 Skill，含 90+ 侦察模块、48 个密钥正则与 80+ 数据源。 |
| [**BrownFineSecurity/iothackbot**](https://github.com/BrownFineSecurity/iothackbot) | ![GitHub Repo stars](https://badgen.net/github/stars/BrownFineSecurity/iothackbot) | 面向 IoT 渗透测试的 Claude Skills 与定制工具集合。 |
| [**cloudflare/security-audit-skill**](https://github.com/cloudflare/security-audit-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/cloudflare/security-audit-skill) | Cloudflare 官方出品：用于多阶段安全审计的编码 agent skill，产出可独立验证的机读发现。 |
| [**Eyadkelleh/awesome-claude-skills-security**](https://github.com/Eyadkelleh/awesome-skills-security) | ![GitHub Repo stars](https://badgen.net/github/stars/Eyadkelleh/awesome-skills-security) | 面向授权渗透测试、CTF 与漏洞赏金的安全工具包：精选 SecLists 字典、注入 payload 与专家级 agent。 |
| [**DeerYang/server-security-init-skill**](https://github.com/DeerYang/server-security-init-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/DeerYang/server-security-init-skill) | 安全初始化与加固全新 Ubuntu/Debian SSH 服务器的 Agent Skill，面向防御性运维（仅用于你有权管理的服务器）。 |
| [**morluto/rea**](https://github.com/morluto/rea) | ![GitHub Repo stars](https://badgen.net/github/stars/morluto/rea) | 内含 `reverse-engineer-anything` Skill，指导 Claude Code / Codex 通过本地 CLI 与 MCP 分析原生程序、JavaScript/Electron 和 .NET，保留证据来源与未知项；原生深度分析需自备 Hopper、Ghidra 或 IDA。 |
| [**salemalem/npmscan-mcp-plugin**](https://github.com/salemalem/npmscan-mcp-plugin) | ![GitHub Repo stars](https://badgen.net/github/stars/salemalem/npmscan-mcp-plugin) | npm 供应链安全 Skills 与远程 MCP：5 个 Skill 指导 Claude Code / Codex / Gemini CLI 在安装或升级 npm 包前检查恶意包、已知漏洞、仿冒包名、维护者变更和安装脚本，并对依赖变更给出 PASS/WARN/FAIL 结论；连接 npmscan.com 免费的只读服务（服务端不开源）。 |

---

## 🧬 女娲 · 人物思维 Skill 生态 (Nuwa / Persona Skills)

由华人开发者 **花叔 ([@alchaincyf](https://github.com/alchaincyf))** 发起的「人物认知操作系统」Skill 生态，是 2026 年中文社区最具影响力的现象级 Skill 玩法——**蒸馏任何人的思维方式**（心智模型、决策启发式、表达 DNA），让 Claude 以特定人物的思维框架运行。

| 项目 | ⭐ Stars | 简介 |
| :--- | ---: | :--- |
| [**alchaincyf/nuwa-skill**](https://github.com/alchaincyf/nuwa-skill) (女娲.skill) | ![GitHub Repo stars](https://badgen.net/github/stars/alchaincyf/nuwa-skill) | 🔧 生态本体。输入任意人物，自动生成一个可运行的人物思维 Skill，下方多数人物 Skill 均由它生成。 |
| [**alchaincyf/zhangxuefeng-skill**](https://github.com/alchaincyf/zhangxuefeng-skill) (张雪峰.skill) | ![GitHub Repo stars](https://badgen.net/github/stars/alchaincyf/zhangxuefeng-skill) | 高考志愿 / 考研 / 职业规划的实战思维框架。 |
| [**alchaincyf/darwin-skill**](https://github.com/alchaincyf/darwin-skill) (达尔文.skill) | ![GitHub Repo stars](https://badgen.net/github/stars/alchaincyf/darwin-skill) | 🔧 让 Skill 无限进化：评估 → 改进 → 测试 → 保留或回滚的自我迭代机制。 |
| [**tmstack/awesome-persona-skills**](https://github.com/tmstack/awesome-persona-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/tmstack/awesome-persona-skills) | 📚 同事.skill、老板.skill、前任.skill、永生.skill…… 人物 Skill 大合集。 |
| [**Panmax/awesome-nuwa**](https://github.com/nuwa-skills/awesome-nuwa) | ![GitHub Repo stars](https://badgen.net/github/stars/nuwa-skills/awesome-nuwa) | 📚 用女娲蒸馏的人物思维框架合集。 |
| [**YannisKiefer/harvey-specter**](https://github.com/YannisKiefer/harvey-specter) | ![GitHub Repo stars](https://badgen.net/github/stars/YannisKiefer/harvey-specter) | 独立的 Harvey Specter 风格对话 Skill：按情境选择谈判、道歉、澄清或支持，附原创示例，并区分角色风格与实际建议。 |

> 此外，作者还用女娲生成了乔布斯、马斯克、芒格、特朗普、Karpathy、纳瓦尔、费曼等多位人物的 `.skill`（均在 1k star 以下），完整清单见上方 awesome 列表与 [作者主页](https://github.com/alchaincyf?tab=repositories)。

---

## 🇨🇳 中文社区 Skills (Chinese Community)

由中文社区作者开发、文档以中文为主或专为中文场景优化的 Skills，对国内用户尤为友好。

| 项目 | ⭐ Stars | 简介 |
| :--- | ---: | :--- |
| [**yzfly/skills · mp-layout**](https://github.com/yzfly/skills/tree/main/skills/mp-layout) | ![GitHub Repo stars](https://badgen.net/github/stars/yzfly/skills) | 公众号排版：越简单越高级——正文 16px / 行距 1.75 / 字距 1 / 两端 16px / 全文一种品牌色 / 3–5 张同风格配图，把 Markdown 转成可直接粘贴进公众号编辑器的内联样式 HTML（零依赖脚本，外链自动转脚注），附 8 项排版体检与按主题的品牌色候选。 |
| [**yzfly/skills · brand-narrative**](https://github.com/yzfly/skills/tree/main/skills/brand-narrative) | ![GitHub Repo stars](https://badgen.net/github/stars/yzfly/skills) | 品牌叙事：基于品牌星球「六种叙事类型（产品 / 能力 / 身份 / 生活方式 / 社群 / 文化）× 三个构件（中心 / 命题 / 逻辑）」，帮品牌找到围绕什么运行，定主辅叙事与阶段策略，对任何新品 / 联名 / 内容只问一句「放进叙事逻辑里成不成立」。 |
| [**whobot-ai/skills · whobot-phonecall-skill**](https://github.com/whobot-ai/skills/tree/main/skills/whobot-phonecall-skill) (呼波特) | ![GitHub Repo stars](https://badgen.net/github/stars/whobot-ai/skills) | 呼波特 AI 电话数字员工官方 Skill：用一句话挑选、体验（网页语音 / 真实电话）、创建和调优会接打真实电话的 AI 员工，上传线索外呼并查进度；涉及费用与真实拨打先确认。一句话安装：「请帮我安装呼波特的电话 Skill https://github.com/whobot-com/openclaw-whobot-skill」，[文档](https://whobot-com.github.io/openclaw-whobot-skill/)。 |
| [**alchaincyf/huashu-design**](https://github.com/alchaincyf/huashu-design) (花叔设计) | ![GitHub Repo stars](https://badgen.net/github/stars/alchaincyf/huashu-design) | 花叔出品的 HTML-native 设计 Skill，让 Claude 直接产出高质量网页设计。 |
| [**op7418/Humanizer-zh**](https://github.com/op7418/Humanizer-zh) | ![GitHub Repo stars](https://badgen.net/github/stars/op7418/Humanizer-zh) | [blader/humanizer](https://github.com/blader/humanizer) 的汉化版，专门消除中文文本中的 AI 生成痕迹。 |
| [**joeseesun/qiaomu-anything-to-notebooklm**](https://github.com/joeseesun/qiaomu-anything-to-notebooklm) | ![GitHub Repo stars](https://badgen.net/github/stars/joeseesun/qiaomu-anything-to-notebooklm) | 面向 NotebookLM 的多源内容处理 Skill，支持微信公众号文章等来源的采集与整理。 |
| [**JimLiu/baoyu-design**](https://github.com/JimLiu/open-artifacts) | ![GitHub Repo stars](https://badgen.net/github/stars/JimLiu/open-artifacts) | 本地运行的 Claude Design Agent Skill，无需 claude.ai/design 即产出精致 UI 原型 / 线框 / 演示稿（自包含 HTML），Opus 4.8 体验最佳。 |
| [**Ceeon/videocut-skills**](https://github.com/Agentchengfeng/chengfeng-videocut-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/Agentchengfeng/chengfeng-videocut-skills) | 用 Claude Code Skills 打造的视频剪辑 Agent。 |
| [**huangserva/skill-prompt-generator**](https://github.com/huangserva/skill-prompt-generator) | ![GitHub Repo stars](https://badgen.net/github/stars/huangserva/skill-prompt-generator) | 基于 Claude Skill 的 AI 人像 Prompt 生成系统，可从特征库智能组合并自动学习扩展。 |
| [**P4nda0s/reverse-skills**](https://github.com/P4nda0s/reverse-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/P4nda0s/reverse-skills) | 逆向工程 Claude Code Skills 插件，中文文档友好。 |
| [**yzfly/douyin-mcp-server**](https://github.com/yzfly/douyin-mcp-server) | ![GitHub Repo stars](https://badgen.net/github/stars/yzfly/douyin-mcp-server) | 提取抖音无水印视频链接与文案，同时支持 MCP 与 Claude Skill（本仓库维护者 [@yzfly](https://github.com/yzfly) 出品）。 |
| [**lyra81604/zhengxi-views**](https://github.com/lyra81604/zhengxi-views) | ![GitHub Repo stars](https://badgen.net/github/stars/lyra81604/zhengxi-views) | 可溯源的基金经理（易方达郑希）投研 Agent Skill：基于其公开观点原文 + 全市场基金真实数据溯源问答与打分，绝不杜撰（⚠️ 仅供研究学习，不构成投资建议）。 |
| [**ASI2030/Fact-Check-X**](https://github.com/ASI2030/Fact-Check-X/tree/main/skills/fact-check-x-complete) | ![GitHub Repo stars](https://badgen.net/github/stars/ASI2030/Fact-Check-X) | 中文开源完整事实核验 Skill：按用户输入动态支持 `N≥1`，从深知晓（普通回答与独立深度研究）、豆包、元宝、DeepSeek、千问采集完整原始回答和引用，拆解原子知识点、核对引用忠实性、逐点权威核验并交付四份可打开报告；语义判断复用当前智能载体，不捆绑外部模型 API。 |
| [**orange2ai/renwei-writing**](https://github.com/orange2ai/renwei-writing) | ![GitHub Repo stars](https://badgen.net/github/stars/orange2ai/renwei-writing) | 「人味儿写作」Agent Skill：编辑文字而不抹去文字背后的人。 |
| [**alchaincyf/huashu-skills**](https://github.com/alchaincyf/huashu-skills) (花叔内容创作) | ![GitHub Repo stars](https://badgen.net/github/stars/alchaincyf/huashu-skills) | 花叔的内容创作 Skills 合集，含 AI 审校、选题生成、视频大纲、素材搜索等 11 个技能。 |
| [**LearnPrompt/luban-skill**](https://github.com/LearnPrompt/luban-skill) (鲁班) | ![GitHub Repo stars](https://badgen.net/github/stars/LearnPrompt/luban-skill) | 「鲁班」Agent skill 打磨工坊：把「能用的 Skill」打磨成「能装、能传播、能验证、能进化」的公共资产（验料·访行·过尺·慢刨·回炉）。 |
| [**Fokkyp/SoftwareCopyright-Skill**](https://github.com/Fokkyp/SoftwareCopyright-Skill) | ![GitHub Repo stars](https://badgen.net/github/stars/Fokkyp/SoftwareCopyright-Skill) | 中国软件著作权申请材料生成器：阅读本地项目自动生成全套 .docx 软著申请材料，全开源，无须再付费购买软著申请服务。 |
| [**handsomestWei/patent-disclosure-skill**](https://github.com/handsomestWei/patent-disclosure-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/handsomestWei/patent-disclosure-skill) | 「中国专利.skill」：从项目文档到可交付的技术交底书，覆盖专利点挖掘、联网国知局查新、脱敏成文与自检闭环。 |
| [**slywen/suxiaosa-shenbao**](https://github.com/slywen/suxiaosa-shenbao) | ![GitHub Repo stars](https://badgen.net/github/stars/slywen/suxiaosa-shenbao) | 科技型中小企业（科小）申报助手 Skill：辅助核对政策指标、评分与申报材料，分熟手/生手双答法，附离线算分与研发费用辅助账工具；不能保证申报结果。自定义许可仅限企业自主申报，禁止用于收费代办。 |
| [**jwangkun/claude-for-financial-services-cn**](https://github.com/jwangkun/claude-for-financial-services-cn) | ![GitHub Repo stars](https://badgen.net/github/stars/jwangkun/claude-for-financial-services-cn) | 面向 A 股金融从业者的 63 个 Claude Skills，基于 Anthropic 官方 claude-for-financial-services 深度适配国内市场。 |
| [**LeastBit/Claude_skills_zh-CN**](https://github.com/LeastBit/Claude_skills_zh-CN) | ![GitHub Repo stars](https://badgen.net/github/stars/LeastBit/Claude_skills_zh-CN) | Anthropic 官方 `anthropics/skills` 仓库的中文学习版，逐个 Skill 翻译讲解，适合中文用户上手官方范例。 |
| [**chubbyguan/chubbyskills**](https://github.com/chubbyguan/chubbyskills) | ![GitHub Repo stars](https://badgen.net/github/stars/chubbyguan/chubbyskills) | 把抖音 / B 站 / 小红书 / 公众号 / X / 播客等中文全渠道内容采集进个人知识库的 13 个 AI Skill，字幕优先免 GPU，附知识库 MCP server。 |
| [**op7418/Video-Wrapper-Skills**](https://github.com/op7418/Video-Wrapper-Skills) | ![GitHub Repo stars](https://badgen.net/github/stars/op7418/Video-Wrapper-Skills) | 归藏（op7418）出品，为访谈视频自动添加综艺风格视觉特效：AI 分析字幕生成建议，用户审批后自动渲染。 |
| [**liangdabiao/amazon-sorftime-research-MCP-skill**](https://github.com/liangdabiao/amazon-sorftime-research-MCP-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/liangdabiao/amazon-sorftime-research-MCP-skill) | 基于 Sorftime MCP 的亚马逊选品分析 Skill，覆盖 Listing 全维度穿透、全品类分析、关键词与差评分析等竞品调研。 |
| [**chenxiachan/xhs-claude-skills**](https://github.com/chenxiachan/xhs-claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/chenxiachan/xhs-claude-skills) | 把小红书笔记一键提取整理进 Obsidian 的 Claude Code 斜杠命令集。 |
| [**kangarooking/x-skills**](https://github.com/kangarooking/x-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/kangarooking/x-skills) | 自动收集素材、确认选题、创作并发布 X（推特）推文到草稿箱的 Skills 工作流。 |
| [**cclank/lanshu-awesome-ai-video-kit**](https://github.com/cclank/lanshu-awesome-ai-video-kit) | ![GitHub Repo stars](https://badgen.net/github/stars/cclank/lanshu-awesome-ai-video-kit) | 「蓝鼠」企业 AI 视频实战工具包：411 个 prompt、15 个模型、7 个 Claude Skill 与 14 篇方法论。 |
| [**leemysw/feishu-docx**](https://github.com/leemysw/feishu-docx) | ![GitHub Repo stars](https://badgen.net/github/stars/leemysw/feishu-docx) | 飞书 / Lark 文档、表格、多维表与 Markdown 互转，AI Agent 友好，支持 Claude Skills 调用。 |
| [**sanshao85/claude-skills-guide**](https://github.com/sanshao85/claude-skills-guide) | ![GitHub Repo stars](https://badgen.net/github/stars/sanshao85/claude-skills-guide) | 《Claude Skills 开发完全指南》，从基础到精通的中文系统教程。 |
| [**YANZHANLIN/ielts-claude-skills**](https://github.com/YANZHANLIN/ielts-claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/YANZHANLIN/ielts-claude-skills) | 雅思备考 AI 教练，4 个无状态 Skill 覆盖写作 / 阅读 / 口语训练。 |
| [**zhaihao118/Micro-Drama-Skills**](https://github.com/zhaihao118/Micro-Drama-Skills) | ![GitHub Repo stars](https://badgen.net/github/stars/zhaihao118/Micro-Drama-Skills) | AI 驱动的短剧全流程自动化：从剧本、角色设计、分镜到视频提交的完整工作流。 |
| [**Fokkyp/claude-skills**](https://github.com/Fokkyp/claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/Fokkyp/claude-skills) | 产品经理实战 Skills 仓库，竞品分析、需求文档等均已在商业环境验证。 |
| [**zouchenzhen/thesis-defense-pptx-skill**](https://github.com/zouchenzhen/thesis-defense-pptx-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/zouchenzhen/thesis-defense-pptx-skill) | 从论文 PDF / LaTeX 生成可编辑的答辩 PPTX，并保留指定 PPT 模板风格。 |
| [**xiaohuailabs/xiaohu-ip-studio**](https://github.com/xiaohuailabs/xiaohu-ip-studio) | ![GitHub Repo stars](https://badgen.net/github/stars/xiaohuailabs/xiaohu-ip-studio) | 开源中文配图技能 + IP 角色库，用「挑认知锚点 → 现编隐喻 → 反 PPT 自检」为中文深度文生成固定角色出演的正文配图。 |
| [**ZeKaiNie/universal-examprep-skill**](https://github.com/ZeKaiNie/universal-examprep-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/ZeKaiNie/universal-examprep-skill) | 通用期末考试极速备考 AI 教练 Skill：基于 LLM Wiki 物理切片惰性加载，从大纲自动初始化备考空间并真题抽测，强调防幻觉。 |
| [**lishuangqiang/backend-agent-resume-scout**](https://github.com/lishuangqiang/backend-agent-resume-scout) | ![GitHub Repo stars](https://badgen.net/github/stars/lishuangqiang/backend-agent-resume-scout) | 面向后端与 AI Agent 求职者的 Skill：从 GitHub 源码证据中筛出真正能写进简历、经得起面试追问的项目，并生成简历项目包。 |
| [**iamzifei/wechat-article-publisher-skill**](https://github.com/iamzifei/wechat-article-publisher-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/iamzifei/wechat-article-publisher-skill) | 一键发布文章到微信公众号的 Claude Skill。 |
| [**GanymedeNil/poxiaoxing-skills**](https://github.com/GanymedeNil/poxiaoxing-skills) (破晓星) | ![GitHub Repo stars](https://badgen.net/github/stars/GanymedeNil/poxiaoxing-skills) | 知名开发者 [@GanymedeNil](https://github.com/GanymedeNil) 出品的破晓星 Skills 仓库，内含「抖音博主分析」技能：采集博主作品、下载视频、抽取截图，并可选用 DashScope FunASR 转写字幕，输出结构化素材供后续分析。 |
| [**dososo/blcaptain-ppt-skill**](https://github.com/dososo/blcaptain-ppt-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/dososo/blcaptain-ppt-skill) | AI 原生·单文件 HTML 演示 Skill：7 套锚定公认设计体系的视觉人格，好看（WCAG/间距/32 维审计）与诚实（反伪造）均由机器强制，零依赖。 |
| [**nathanskill/niubiskill**](https://github.com/nathanskill/niubiskill) | ![GitHub Repo stars](https://badgen.net/github/stars/nathanskill/niubiskill) | 商业化决策 Skill：打断无收入验证的瞎忙——找到离真实收钱最近的一步，二选一（引流 / 成交），停掉一件分散精力的事，并给出 7 天证据测试。 |
| [**zhuyep/shiji-tongjian-decisions**](https://github.com/zhuyep/shiji-tongjian-decisions) | ![GitHub Repo stars](https://badgen.net/github/stars/zhuyep/shiji-tongjian-decisions) | 史鉴人生抉择：对照《史记》《资治通鉴》原文，比较现实选择、隐性代价与类比边界；附虚构示例和引文核验工具，不作命运预测或专业决策建议。 |
| [**danfeistar/house-skills-kit**](https://github.com/danfeistar/house-skills-kit) | ![GitHub Repo stars](https://badgen.net/github/stars/danfeistar/house-skills-kit) | 中文房产 Skills 库：按身份拆分可独立安装的技能（房开企业 / 一手案场销售 / 策划 / 二手经纪 / 渠道分销 / 购房者 / 房产自媒体），每个技能含 SKILL.md + playbook + README 三件；配套 `calc-toolkit` 35 城规则库计算工具，提供规则来源与版本记录，使用时需核对适用地区和有效期；另附品牌顾问技能模板生成器（4 类角色原型 × 31 业务模块）。不使用外部 API，纯提示词 + 本地 Python 工具。 |
| [**Koloyaaa/foreign-academic-translator**](https://github.com/Koloyaaa/academic-translation-toolkit) | ![GitHub Repo stars](https://badgen.net/github/stars/Koloyaaa/academic-translation-toolkit) | 把英、法等外文学案整理成中文学习材料：保留章节、术语、公式、表格与练习结构，可查七大学科词库，并导出 HTML、DOCX 或 Markdown。 |
| [**korey2028-prog/resume-claim-guard**](https://github.com/korey2028-prog/resume-claim-guard) | ![GitHub Repo stars](https://badgen.net/github/stars/korey2028-prog/resume-claim-guard) | 中文求职 Skill：从岗位 JD 出发，先反问并锁定真实经历，再写定向简历；逐条把表述拉回可证明的事实，阻止 AI 编造数字或把"参与"拔高成"主导"，并预演面试追问。支持 Claude Code / Codex / WorkBuddy，MIT 开源。 |
| [**TTNAN/earnings-card**](https://github.com/TTNAN/earnings-card) (财报卡) | ![GitHub Repo stars](https://badgen.net/github/stars/TTNAN/earnings-card) | 输入美股代码，从 SEC EDGAR 官方 XBRL 财报生成最多 7 张可直接分享的财报卡：一句话结论、营收构成、利润拆解、利润率趋势、现金流、管理层指引与横版封面，免 API Key；只用财报数字，不做荐股。 |
| [**TTNAN/wps-agent-skills**](https://github.com/TTNAN/wps-agent-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/TTNAN/wps-agent-skills) | 专为 WPS Office 打造的 Agent 技能包：文字、表格、演示三件套外加 PowerShell 规范，纯 PowerShell + COM 驱动，零依赖，真机验证（Windows）。 |
| [**TTNAN/fangge-junshi**](https://github.com/TTNAN/fangge-junshi) (防割军师) | ![GitHub Repo stars](https://badgen.net/github/stars/TTNAN/fangge-junshi) | 前券商投顾打造的反忽悠 Skill：把理财经理、保险代理、荐股群的话术贴进来，按 24 条附监管官方出处的红旗清单逐条拆解（不构成投资建议）。 |
| [**TTNAN/agent-craft-cn**](https://github.com/TTNAN/agent-craft-cn) | ![GitHub Repo stars](https://badgen.net/github/stars/TTNAN/agent-craft-cn) | 中文原生的 Agent 软件开发方法论技能包：需求澄清、计划先行、TDD、五维评审、系统化调试、小步重构、中文技术写作、复盘，外加总控 skill 按任务大小拼流程，共 9 个 skill。 |
| [**Samuel-Shek/prompt-optimizer-skill**](https://github.com/Samuel-Shek/prompt-optimizer-skill) | ![GitHub Repo stars](https://badgen.net/github/stars/Samuel-Shek/prompt-optimizer-skill) | 把含糊或信息不全的需求，整理成可直接使用的提示词；适用于所有能读取 Skill 的 AI agent，提供中英双文，不限于某一个工具。 |
| [**alchaincyf/huashu-art-motion**](https://github.com/alchaincyf/huashu-art-motion) | ![GitHub Repo stars](https://badgen.net/github/stars/alchaincyf/huashu-art-motion) | 花叔的艺术动画 Skill：36 种艺术风格、9 种解说语法、8 种参数化片段，让编码 Agent 用代码把画面做成动画与口播整片，附完整样片。 |
| [**hujjun/mcd-saver-strategist**](https://github.com/hujjun/mcd-saver-strategist) | ![GitHub Repo stars](https://badgen.net/github/stars/hujjun/mcd-saver-strategist) | 基于麦当劳中国官方 MCP 的省钱点餐 Skill：拉取门店菜单与全部可用优惠券，用确定性算法穷举出总价最低的合规组合（示例：巨无霸套餐 ¥47 → ¥21.9）。非麦当劳官方产品。 |
| [**ZhuLinsen/alphasift**](https://github.com/ZhuLinsen/alphasift) (AlphaSift) | ![GitHub Repo stars](https://badgen.net/github/stars/ZhuLinsen/alphasift) | 多市场定量选股、14 工具 + 4 资源只读 STDIO MCP 与无前瞻 Walk-Forward K 线形态回放引擎；覆盖 A 股/美/港/日/韩/台/印 7 市场，零实盘交易权限（Apache-2.0，仅供研究参考）。 |
| [**jiji262/douyin-downloader · douyin-dl**](https://github.com/jiji262/douyin-downloader/tree/main/skills/douyin-dl) | ![GitHub Repo stars](https://badgen.net/github/stars/jiji262/douyin-downloader) | 抖音 Agent Skill：通过 `douyin-dl` 命令行查抖音热榜、按关键词搜作品、看用户主页资料、按时长录制直播、转写本地音视频，每条命令只输出一行 JSON，Claude Code、Codex 等 Agent 可直接判断结果；需本机安装 `douyin-dl-cli`，搜索要先登录抖音。 |
| [**zhuchenyan212/wechat-account-guard**](https://github.com/zhuchenyan212/wechat-account-guard) (个微账号体检与封号自救) | ![GitHub Repo stars](https://badgen.net/github/stars/zhuchenyan212/wechat-account-guard) | 个人微信号账号体检与封号自救 Skill：风险分级、封禁类型判断、申诉材料清单、7 天恢复 SOP 与事件复盘模板，附健康自检 CSV 与报告模板；以规则、模板和人工判断为主，不代申诉、不承诺解封、不指导规避平台风控。 |
 | [**yuzhang-zhong/everyday-AIsafety-advisor**](https://github.com/yuzhang-zhong/everyday-AIsafety-advisor) (每日 AI 安全教练) | ![GitHub Repo stars](https://badgen.net/github/stars/yuzhang-zhong/everyday-AIsafety-advisor) | 每天给你一件几分钟能做完的安全小事，从锁好主邮箱到限制 Agent 能碰的文件，共 100 条，记得做到哪一条；配套《高性价比安全指南》。 |
 | [**yuzhang-zhong/HowToGetAlong · relationship-guide**](https://github.com/yuzhang-zhong/HowToGetAlong/tree/main/skills/relationship-guide) (高性价比关系指南) | ![GitHub Repo stars](https://badgen.net/github/stars/yuzhang-zhong/HowToGetAlong) | 回答人际沟通问题前先查书里的 274 条，按证据等级排序，注明出自第几章第几条，书里没有依据就直说。 |

---

## 🛠️ 工具与基础设施 (Tools & Infrastructure)

用于运行、测试、部署或增强 Claude Skills 的周边工具。

| 项目 | 类型 | ⭐ Stars | 简介 |
| :--- | :--- | ---: | :--- |
| [**vercel-labs/skills**](https://github.com/vercel-labs/skills) | Skill 工具 | ![GitHub Repo stars](https://badgen.net/github/stars/vercel-labs/skills) | Vercel 官方出品的开放式 agent skills 工具，一行 `npx skills` 即可发现、安装与管理 Skills。 |
| [**diet103/claude-code-infrastructure-showcase**](https://github.com/diet103/claude-code-infrastructure-showcase) | 基建参考 | ![GitHub Repo stars](https://badgen.net/github/stars/diet103/claude-code-infrastructure-showcase) | 经生产环境验证的 Claude Code 基础设施参考库，为企业级部署提供参考架构。 |
| [**glitternetwork/pinme**](https://github.com/glitternetwork/pinme) | 一键部署 | ![GitHub Repo stars](https://badgen.net/github/stars/glitternetwork/pinme) | 单条命令部署前端应用，原生支持 Claude Code Skills 集成。 |
| [**browserwing/browserwing**](https://github.com/browserwing/browserwing) | 浏览器自动化 | ![GitHub Repo stars](https://badgen.net/github/stars/browserwing/browserwing) | 把浏览器操作封装成 MCP 命令或 Claude Skill，让智能体直接调用命令控制浏览器，省去高 token 的 LLM 交互。 |
| [**skills-directory/skill-codex**](https://github.com/skills-directory/skill-codex) | 跨智能体 | ![GitHub Repo stars](https://badgen.net/github/stars/skills-directory/skill-codex) | 将 prompt 委派给 Codex 执行的 Claude Code skill，实现 Claude 与 Codex 协同。 |
| [**alirezarezvani/claude-code-skill-factory**](https://github.com/alirezarezvani/claude-code-skill-factory) | Skill 工厂 | ![GitHub Repo stars](https://badgen.net/github/stars/alirezarezvani/claude-code-skill-factory) | 构建与发布 Claude Code Skills 的开源工具包，快速搭建标准化开发流水线。 |
| [**sandiiarov/skill-creator**](https://github.com/sandiiarov/skill-creator) | Skill 生成 | ![GitHub Repo stars](https://badgen.net/github/stars/sandiiarov/skill-creator) | 把任意 MCP server、OpenAPI 规范或 GraphQL 端点在运行时转成 CLI 的 Skill 生成器。 |
| [**K-Dense-AI/claude-skills-mcp**](https://github.com/K-Dense-AI/claude-skills-mcp) | Skill 检索 | ![GitHub Repo stars](https://badgen.net/github/stars/K-Dense-AI/claude-skills-mcp) | 用向量检索搜索与调取 Claude Agent Skills 的 MCP server。 |
| [**majiayu000/claude-skill-registry**](https://github.com/majiayu000/claude-skill-registry) | Skill 目录 | ![GitHub Repo stars](https://badgen.net/github/stars/majiayu000/claude-skill-registry) | 号称最全的 Claude Code Skills 注册表，配套网页检索站点。 |
| [**instavm/open-skills**](https://github.com/instavm/open-skills) | 跨平台运行器 | ![GitHub Repo stars](https://badgen.net/github/stars/instavm/open-skills) | 让 Claude Skills 在本地运行于**任何 LLM** 之上，打破模型限制。 |
| [**smallnest/goskills**](https://github.com/smallnest/goskills) | 跨 LLM 运行器 | ![GitHub Repo stars](https://badgen.net/github/stars/smallnest/goskills) | 知名 Go 开发者 smallnest 出品，让 OpenAI 等任意 LLM 也能使用 Claude Skills，并可作为子智能体。 |
| [**wanghuan9/skill-manager**](https://github.com/wanghuan9/skilldock) (SkillDock) | Skill 管理 | ![GitHub Repo stars](https://badgen.net/github/stars/wanghuan9/skilldock) | 安装、查看、更新与同步 AI skills 与 MCP servers 的管理器，支持 Git-aware 更新以跟踪上游变更与本地修改。 |
| [**alvinunreal/lazyskills**](https://github.com/alvinunreal/lazyskills) | Skill 管理 | ![GitHub Repo stars](https://badgen.net/github/stars/alvinunreal/lazyskills) | 面向 agent skills 的极速「任务控制台」，在终端中快速浏览、查看与管理本地 Skills。 |
| [**alexknowshtml/claude-memory-health**](https://github.com/alexknowshtml/claude-memory-health) | 记忆审计 | ![GitHub Repo stars](https://badgen.net/github/stars/alexknowshtml/claude-memory-health) | 审计 MEMORY.md 索引的 Claude Code skill：检查体积、孤儿项、断链与陈旧度，帮你保持记忆索引健康。 |
| [**moatazhamada/ai-omni-skills**](https://github.com/moatazhamada/ai-omni-skills) | 跨工具同步 | ![GitHub Repo stars](https://badgen.net/github/stars/moatazhamada/ai-omni-skills) | 以单一 `SKILL.md` 为事实源 + 跨工具同步工具包（MCP server、共享指令、一键打通 Claude Code/Codex/Gemini/Kimi/Cursor/Kilocode/OpenCode），解决在多工具间技能碎片化的问题。 |
| [**GBSOSS/mcp-to-skill-converter**](https://github.com/GBSOSS/-mcp-to-skill-converter) | MCP 转换 | ![GitHub Repo stars](https://badgen.net/github/stars/GBSOSS/-mcp-to-skill-converter) | 把任意 MCP server 转换成 Claude Skill，节省约 90% 上下文。 |
| [**huifer/skill-security-scan**](https://github.com/huifer/skill-security-scan) | 安全扫描 | ![GitHub Repo stars](https://badgen.net/github/stars/huifer/skill-security-scan) | 安装第三方 Skill 前先做安全审查的命令行工具，检测窃取数据或破坏系统的恶意代码。 |
| [**Xquik-dev/x-twitter-scraper**](https://github.com/Xquik-dev/x-twitter-scraper) | 数据抓取 | ![GitHub Repo stars](https://badgen.net/github/stars/Xquik-dev/x-twitter-scraper) | X/Twitter 数据抓取技能，提供 MCP 服务器与 REST API，含 20 个提取工具。 |
| [**Continuum-AI-Corp/OrcaReplay**](https://github.com/Continuum-AI-Corp/OrcaReplay) | 运行录制回放 | ![GitHub Repo stars](https://badgen.net/github/stars/Continuum-AI-Corp/OrcaReplay) | 把 Skill / coding agent 与模型 provider 之间的真实请求原样录成本地 trace：`orca replay last` 断网重放，稳定复现一次失败的 Skill 调用；`orca compare` 从同一 checkpoint 换模型对照。自带 `orca mcp`（list/show/checkpoints/graph/replay/compare 六个工具）可作为 MCP server 接入，也能直接当 coding-agent skill 用。 |
| [**lognorm/lognorm-mcp**](https://github.com/lognorm/lognorm-mcp) | SEO/GEO 增长 | ![GitHub Repo stars](https://badgen.net/github/stars/lognorm/lognorm-mcp) | 托管式 MCP 服务（[lognorm.com](https://lognorm.com)），把网站的 SEO/GEO 增长待办（站点审计、修复、内容草稿、AI 可见度追踪）交给 Claude Code、Codex 和 Cursor 处理；OAuth 登录，无需 API Key，免费方案支持 1 个网站。 |
| [**cloudishai/skills**](https://github.com/cloudishai/skills) | 部署托管 | ![GitHub Repo stars](https://badgen.net/github/stars/cloudishai/skills) | Cloudish 部署 Skill：把 Dockerfile、源码目录或容器镜像交给 Cloudish 在服务端构建（无需本地 Docker），运行为常驻容器并返回上线网址；支持持久化存储卷与加密密钥，Agent 可免注册自行创建 API 密钥，消费不超过预付额度。附 Claude Code 插件清单。 |
| [**Kruhlikau/subagent-tuner**](https://github.com/Kruhlikau/subagent-tuner) | 子智能体调度 | ![GitHub Repo stars](https://badgen.net/github/stars/Kruhlikau/subagent-tuner) | Claude Code 的 mod：为每个子智能体选择模型和推理强度，可在启动前询问、按任务类型推荐，或用保存的默认值覆盖智能体自己指定的模型；`claude -p` 与 SDK 运行不受影响。 |
| [**Frank-Masciopinto/ironheights**](https://github.com/Frank-Masciopinto/ironheights) | 安全扫描 | ![GitHub Repo stars](https://badgen.net/github/stars/Frank-Masciopinto/ironheights) | 开源、本地运行的 Agent Skills 安全扫描 CLI：安装前用 `npx ironheights scan <技能目录>` 检查含 `SKILL.md` 的技能是否有提示注入、读取凭据、远程执行安装与持久化等风险，适用于 Claude Code、Codex、Cursor、OpenClaw 等；只把文件当数据读取、不执行、无遥测，可输出 JSON / SARIF；默认版本检查可关闭。基于固定静态规则，未发现问题不代表绝对安全。 |
| [**f-o-x11/deed-page-skill**](https://github.com/f-o-x11/deed-page-skill) | 部署托管 | ![GitHub Repo stars](https://badgen.net/github/stars/f-o-x11/deed-page-skill) | deed.page 发布 Skill：用一次 curl 请求把 Agent 生成的 HTML 或静态文件夹发布到公开 URL（`https://<slug>.deed.page/`），免费套餐无需注册账号；支持 Claude Code、Codex、Cursor（`npx skills add f-o-x11/deed-page-skill`）。官网 https://deed.page · 文档 https://deed.page/docs |
| [**blockdancez/PreviewShip**](https://github.com/blockdancez/PreviewShip) | 部署托管 | ![GitHub Repo stars](https://badgen.net/github/stars/blockdancez/PreviewShip) | PreviewShip 技能与 MCP 服务（MIT）：含 `share-claude-code-chat` / `share-codex-chat` 会话导出技能与 `previewship-mcp`，把 Agent 生成的 HTML、Markdown、PDF 或静态构建产物（`dist`/`build`/`out`）一键部署为固定 HTTPS 预览链接，支持版本回滚与免注册试用。官网 https://previewship.com · 文档 https://previewship.com/docs/mcp |
| [**Aident-AI/aident-skill**](https://github.com/Aident-AI/aident-skill) | 工具接入 | ![GitHub Repo stars](https://badgen.net/github/stars/Aident-AI/aident-skill) | Aident Loadout 的官方 Agent Skill（MIT，托管服务见 [aident.ai](https://aident.ai)）：让 Claude Code、Codex 等智能体在运行时发现并调用 Gmail、Slack、Linear、Notion 等工作应用与平台工具；已连接账号由 Aident Vault 托管，执行前做成本/风险预检，每次调用留有审计记录；也可通过远程 MCP（`https://loadout.aident.ai/mcp`）接入。安装见[官方接入说明](https://aident.ai/SETUP.md)；托管服务闭源，按量付费。 |
| [**loootai/looot-skills**](https://github.com/loootai/looot-skills) | 数据接入 | ![GitHub Repo stars](https://badgen.net/github/stars/loootai/looot-skills) | looot 官方 Agent Skills（MIT）：通过一个 API Key 和预付余额调用商业数据接口，覆盖工作邮箱与电话查询、邮箱验证、公司与人员补全、网页转 Markdown；同时提供远程 MCP 服务器（托管服务见 [looot.ai](https://looot.ai)），按调用付费，无免费额度。 |
| [**melthond/sharpen**](https://github.com/melthond/sharpen) | Claude Code 插件 | ![GitHub Repo stars](https://badgen.net/github/stars/melthond/sharpen) | 开启后，根据对话、代码和已安装的技能、代理与 MCP 工具，把每条提示词改写成具体的提示词，并在开始执行前请你确认。 |

---

## 📚 精选资源集合 (Awesome Collections)

社区其他维护者整理的相关 Awesome 列表，便于交叉参考。

| 项目 | ⭐ Stars | 简介 |
| :--- | ---: | :--- |
| [**ComposioHQ/awesome-claude-skills**](https://github.com/ComposioHQ/awesome-claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/ComposioHQ/awesome-claude-skills) | 目前 Star 最高的 Claude Skills Awesome 列表，由 Composio 团队维护，收录海量 Skills、资源与工具。 |
| [**sickn33/antigravity-awesome-skills**](https://github.com/sickn33/agentic-awesome-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/sickn33/agentic-awesome-skills) | 面向 Antigravity 场景的 Skills 精选列表，补充了大量社区贡献的资源与用法。 |
| [**VoltAgent/awesome-agent-skills**](https://github.com/VoltAgent/awesome-agent-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/VoltAgent/awesome-agent-skills) | 另一视角下的 Agent / Claude Skills 资源精选合集，含不同的工具与案例。 |
| [**travisvn/awesome-claude-skills**](https://github.com/travisvn/awesome-claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/travisvn/awesome-claude-skills) | 精选的 Claude Skills、资源和工具列表，特别关注 **Claude Code** 的工作流集成。 |
| [**BehiSecc/awesome-claude-skills**](https://github.com/BehiSecc/awesome-claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/BehiSecc/awesome-claude-skills) | 另一份高 Star 的 Claude Skills 精选列表。 |
| [**davepoon/buildwithclaude**](https://github.com/davepoon/buildwithclaude) | ![GitHub Repo stars](https://badgen.net/github/stars/davepoon/buildwithclaude) | 一站式中心，集中发现 Skills、Agents、Commands、Hooks、Plugins 与 Marketplace 资源。 |
| [**abubakarsiddik31/claude-skills-collection**](https://github.com/abubakarsiddik31/claude-skills-collection) | ![GitHub Repo stars](https://badgen.net/github/stars/abubakarsiddik31/claude-skills-collection) | 汇集官方与社区构建的 Claude Skills，便于一站式浏览扩展 Anthropic 能力。 |
| [**karanb192/awesome-claude-skills**](https://github.com/karanb192/awesome-claude-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/karanb192/awesome-claude-skills) | 50+ 经验证的 Claude Skills 精选，覆盖 TDD、调试、Git 工作流、文档处理等，社区驱动持续维护。 |
| [**hesreallyhim/awesome-claude-code**](https://github.com/hesreallyhim/awesome-claude-code) | ![GitHub Repo stars](https://badgen.net/github/stars/hesreallyhim/awesome-claude-code) | 覆盖 Claude Code 全生态的头部 Awesome 列表：Skills、Hooks、Slash Commands、Agent 编排、插件与应用，附详尽资源索引，社区认可度极高。 |
| [**heilcheng/awesome-agent-skills**](https://github.com/heilcheng/awesome-agent-skills) | ![GitHub Repo stars](https://badgen.net/github/stars/heilcheng/awesome-agent-skills) | 聚合 Agent Skills 教程、指南与目录（Directories）的精选集，适合系统性了解各家 skills 资源入口。 |
| [**github/awesome-copilot**](https://github.com/github/awesome-copilot) | ![GitHub Repo stars](https://badgen.net/github/stars/github/awesome-copilot) | GitHub 官方维护，汇集社区贡献的 instructions、agents、skills 与配置，帮助用好 GitHub Copilot（含大量遵循开放标准的 Agent Skills）。 |

---

## 📝 深度文章 (Articles)

帮助你深入理解技术原理和未来趋势的高质量文章。

- [**Bringing Anthropic Skills to GitHub Copilot**](https://tiberriver256.github.io/ai%20and%20technology/skills-catalog-part-1-indexing-ai-context/)  
  探讨如何将 Anthropic Skills 的概念引入到 GitHub Copilot 及上下文索引中。这篇文章对于理解 Skills 如何跨平台迁移和集成具有很高的参考价值。

---

## 👤 关于作者 (About)

本项目由 **云中江树** 整理维护，致力于推动 AI 智能体技术在中文社区的普及与发展。

- **GitHub**: [@yzfly](https://github.com/yzfly)
- **公众号**: 云中江树

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=yzfly/awesome-skills-zh&type=Date)](https://star-history.com/#yzfly/awesome-skills-zh&Date)
