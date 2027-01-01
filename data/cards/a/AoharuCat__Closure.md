# AoharuCat/Closure

⭐ 236 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/AoharuCat/Closure) · [官网](https://aoharucat.github.io/Closure/) · 个人维护 · 中文 README

**给小说作者的本地优先 AI 长篇创作 IDE：查设定、写正文、做审校**

基于 Electron 的桌面写作 IDE，Fork 自 OrisonSpace（Apache-2.0），整体以 AGPL-3.0 发布。手稿以 Markdown/YAML 与本地 Git 历史存于本地。核心机制包括：双层世界账本（客观真相与读者所知分开记录）配合世界图谱做设定改动涟漪追踪；11 维细纲体检与两阶段成稿；本地 llmlint 引号掩码去 AI 味与跨章复读雷达；SillyTavern 预设隔离沙盒；全年龄/R18 物理分轨。当前为 v0.5.2 实验性版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双层账本与世界图谱：改动前文设定自动标出受波及章节
- 本地 llmlint 去味与词级 Diff 审批，支持逐段回退
- 自备 SillyTavern 预设隔离沙盒（QuickJS-NG）与全年龄/R18 分轨
- 多通道接入：Google Antigravity 免 Key、Claude Agent SDK、OpenAI/Anthropic/Gemini/DeepSeek/OpenRouter API 与本地 Ollama

## 适用场景

- 连载百万字网文时防吃书、防角色掉马
- 同人创作导入原作资料考据并管控人物知情边界
- 把 SillyTavern 预设迁入受控沙盒写长篇
- 多方案推演剧情走向，经影子 Git 分支合并入主线

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: > 开源免费、本地优先的 AI 长篇小说创作 IDE —— 让人类当导演，让 AI 查设定、写正文、做审校。
> L21: > 📌 **这是 Closure** — 源自 OrisonSpace（Apache-2.0）、免费开源、本地优先的 AI 长篇小说创作 IDE。你的手稿永远以普通 Markdown / YAML 文件和本地 Git 历史留在自己
> L106: - **全通道模型直连 + AGY 定制隔离写作 Agent** — 支持 **Google Antigravity CLI（`agy`）免 Key 定制隔离写作 Agent**（零污染本机全局 CLI 配置、默认打通受控工具桥

## 星数曲线

```mermaid
xychart-beta
    title "AoharuCat/Closure 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 257
    line [20, 21, 103, 166, 170, 171, 174, 177, 184, 207, 212, 215, 218, 232, 234, 236]
```

2026-12-03 20 → 2027-01-01 236（+216）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `be1b034d7bed` · [字段定义](../../DATASET.md)*
