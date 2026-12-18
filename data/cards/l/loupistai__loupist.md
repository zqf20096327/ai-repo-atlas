# loupistai/loupist

⭐ 141 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/loupistai/loupist) · [官网](https://loupist.com) · 组织维护

**本地优先的 AI 投资研究桌面应用，为个人投资者构建可持续积累的研究记忆**

开源桌面应用，将用户已付费的 CLI AI Agent（OpenAI Codex、Claude、Gemini、Grok、OpenCode 等）接入本地工作区，提供三块核心机制：World 供应链事实图谱（每条边回链原文逐字引用与字节偏移）、Lens Markdown 研究维基（含 0-LLM 精确小数校验）、原生图表与 Chart Script（Agent 读取用户画的趋势线并生成指标脚本）。支持券商/交易所 Open API 与自定义 MCP、本地定时自动化。macOS 13.4+ Apple Silicon 与 Windows x64 提供安装包，MIT 许可，本地运行无遥测；本身不下单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- World 供应链图谱：每条事实链接逐字原文引用与字节偏移，可追溯多跳路径
- Lens Markdown 维基带 0-LLM 精确小数校验，零幻觉零 token 成本地核对报告数字
- Agent 读取用户在 K 线图上画的趋势线/价位并编写 Chart Script 指标与信号
- 本地 collectors、券商 Open API/MCP 接入与定时自动化，脚本经 SHA-256 校验防意外改动

## 适用场景

- 长期跟踪供应链关系并核验公司披露数字
- 让 AI 在我画的趋势线基础上生成自定义指标与突破警报
- 通过本地脚本同步券商持仓做只读组合跟踪
- 设置工作日清晨的持仓与财报/公告监控简报

## 场景标签

`知识图谱` `金融量化` · 领域:知识与检索

## 证据(README 行号)

> L3:  The local-first AI Investment OS.
> L5:  Loupist gives your AI agent a compounding memory and live native tools — right on your machine.
> L26: Loupist connects both halves in one open-source desktop app powered by the AI subscription you already pay for (**O

## 星数曲线

```mermaid
xychart-beta
    title "loupistai/loupist 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18"]
    y-axis "stars" 0 --> 145
    line [4, 6, 8, 9, 67, 78, 82, 83, 85, 114, 121, 122, 133]
```

2026-11-25 4 → 2026-12-18 133（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1e3017c1d093` · [字段定义](../../DATASET.md)*
