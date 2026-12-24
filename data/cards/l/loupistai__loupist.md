# loupistai/loupist

⭐ 205 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/loupistai/loupist) · [官网](https://loupist.com) · 组织维护

**给投资者的本地优先 AI 投研工作台**

Loupist 是一款本地优先的桌面投研应用，将 AI 对话、知识图谱（World）、Obsidian 风格 Markdown wiki（Lens）、原生 K 线图与图表脚本、自选列表和组合管理整合在同一工作区。用户接入已有的 CLI AI agent（OpenAI Codex、Claude、Gemini、Grok、OpenCode），agent 读取财报、电话会纪要等材料后把带逐字引用的事实写入本地图谱；数字校验采用 0-LLM 精确十进制规则，规避幻觉。支持券商/交易所 Open API、自定义 MCP、本地 Python/Node 脚本收集器与定时自动化。提供 macOS（Apple Silicon）与 Windows 安装包，无遥测、无托管账户。README 声明不提供投资建议与自动交易执行。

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

- World 图谱存储带逐字字节范围来源引用的可验证事实，跨对话复用
- Lens 提供 0-LLM 精确十进制数字校验，无 token 成本
- agent 可读写图表绘制与 Chart Script 自定义指标、信号告警
- 本地 collector/bridge 脚本以草稿启动并校验 SHA-256，实盘下单需人工批准

## 适用场景

- 让 AI agent 持续阅读财报与研报并沉淀可溯源的供应链知识图谱
- 在本地跟踪全球股票、外汇与数字资产的组合与自选列表
- 通过券商 Open API 同步只读持仓，并配置定时晨报自动化
- 在 K 线图上画趋势线并让 agent 生成自定义指标与突破信号

## 场景标签

`金融量化` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3:  The local-first AI Investment OS.
> L40: Turn on **Knowledge** in chat and your AI agent stops starting from zero. As it reads earnings calls, filings, tran
> L74: - **Broker / Exchange Open API & Custom MCP**: Connect your own broker or exchange Open API or any custom MCP serve

## 星数曲线

```mermaid
xychart-beta
    title "loupistai/loupist 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 225
    line [4, 6, 8, 9, 67, 78, 82, 83, 85, 114, 121, 122, 133, 141, 144, 145, 196, 203, 205]
```

2026-11-25 4 → 2026-12-24 205（+201）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1efa2376ec43` · [字段定义](../../DATASET.md)*
