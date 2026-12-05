# gbessoni/seobuild-onpage

⭐ 268 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/gbessoni/seobuild-onpage) · 个人维护

**给 SEO 从业者的 Claude Code 技能：生成兼顾搜索排名与 LLM 引用的页面草稿**

以 Claude Code/Codex/OpenClaw 技能形式分发：按关键词拉取当前搜索结果，分析已排名页面的缺口，按 74 项质量清单生成或重写页面草稿，低于 63/74 分标记问题项并输出记分卡。数据层为 BYOK：核心依赖 DataForSEO，可选接入 GSC、Ahrefs、SEMRush（经 MCP），无 key 时回退到网页搜索。策略编码覆盖传统 SEO、GEO/LLM SEO（200 字符 AI Summary Nugget、500-token chunk 架构）、DOM 信号与本地 GBP 优化。提供免费在线可见性审计与托管 MCP 端点，托管付费计划即将推出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 74 项质量清单，低于 63/74 的草稿被标记并输出记分卡
- GEO 策略：200 字符 AI Summary Nugget 与 500-token chunk 架构
- BYOK 数据集成：DataForSEO 核心，GSC/Ahrefs/SEMRush 可选，无 key 回退网页搜索
- 支持 Claude Code 插件一键安装，另提供 Codex/OpenClaw 手动克隆路径

## 适用场景

- 为新关键词生成对标当前排名页面缺口的内容草稿
- 重写已有页面并生成逐项修改说明
- 为本地服务页生成符合本地 SEO/GBP 要求的内容
- 用免费在线审计检查页面的 AI 可见性

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: An open-source skill for Claude Code, Codex, and Grok Bot. It pulls current search results for a keyword, finds gaps
> L48: - 200-char AI Summary Nugget at top of every page, designed for Perplexity/Gemini/ChatGPT to cite as a consensus so
> L153: Pages scoring below 63/74 get flagged with specific items to fix. The scorecard is printed at the end of every out

## 星数曲线

```mermaid
xychart-beta
    title "gbessoni/seobuild-onpage 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-30", "2026-12-05"]
    y-axis "stars" 259 --> 269
    line [263, 260, 264, 265, 266, 267, 268, 268]
```

2026-11-02 263 → 2026-12-05 268（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2f6aec443743` · [字段定义](../../DATASET.md)*
