# AoharuCat/Closure

⭐ 236 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/AoharuCat/Closure) · [官网](https://aoharucat.github.io/Closure/) · 个人维护 · 中文 README

**本地优先的 AI 长篇小说创作 IDE，人当导演 AI 写稿审校**

基于 Electron 的桌面端 AI 小说创作 IDE，Fork 自 OrisonSpace（Apache-2.0），整体以 AGPL-3.0-or-later 发布。手稿以 Markdown/YAML 与本地 Git 存于本地磁盘。核心机制包括双层账本（客观事实 vs 读者所知）防吃书、改前文设定自动追踪波及章节、BYO SillyTavern 预设隔离沙盒、全年龄/R18 物理分轨、本地去 AI 味扫描与词级 Diff 审批。模型接入支持多家 API、Antigravity CLI 免 Key 通道与本地 Ollama/llama.cpp。仍处试验性版本。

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

- 双层账本与世界图谱：改一条前文设定自动标出受影响章节
- BYO 酒馆预设隔离沙盒与全年龄/R18 物理分轨单向防回流
- 本地 0 费用去 AI 味扫描（引号掩码）与词级 Diff 逐段审批
- 影子 Git 分支多开推演与三路合并，主线手稿不受污染

## 适用场景

- 网文连载中维护百万字级设定一致性，防止吃书与掉马
- 导入自己惯用的 SillyTavern 预设在受控沙盒里写长篇
- 多方案试写不同剧情走向，满意后再合入主线
- 离线或弱网环境下用本地模型完成写作与语义检索

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `e39f6a2d5b65` · [字段定义](../../DATASET.md)*
