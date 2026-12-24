# chadi0x/TheBigBrother

⭐ 806 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/chadi0x/TheBigBrother) · [官网](https://thebigbrother.cloud/) · 个人维护

**面向安全调查者的自托管 OSINT 平台：158 个工具统一到一个面板**

自托管的 OSINT、网络威胁与暴露面核查平台，提供仪表盘、CLI（bb）、REST API v2 与 MCP server 四种界面。158 个工具分属 16 个工具包（网络侦察、威胁情报、身份核查、取证、区块链等），统一走 ToolSpec→ResultEnvelope 契约，结果写入 SQLite 案件库并生成证据图、IOC、SHA-256 封印，支持 watchlist 快照 diff、webhook 与 Markdown/HTML/STIX 2.1/MISP/PDF 报告。157/158 工具无需 API key。仅限对授权资产使用，主动与针对个人的工具需 authorized=true 门控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 158 个工具（98 原生插件 + 60 适配模块）统一注册表与结果契约
- 157 个工具无需 API key 即可运行基线路径
- 原生 MCP server（stdio + HTTP），agent 可调用全部工具
- SQLite 案件库、证据图与 SHA-256 证据封印

## 适用场景

- 对授权资产做被动侦察与暴露面核查
- 对域名/个人做多维度聚合调查并生成报告
- 通过 watchlist 监控目标变化并推送 webhook 告警
- 把工具暴露给 Claude/Cursor 等 agent 通过 MCP 调用

## 场景标签

`网络安全` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: **A self-hosted OSINT, cyber-threat and exposure platform with a premium dashboard, CLI, REST API, MCP server, evide
> L43: The Big Brother is a **single-surface intelligence workspace** for defensive security research, passive reconnaissa
> L49: - A **native MCP server** so Claude, Cursor, Codex, Ollama and other agents can call every tool.
> L52: The platform is **keyless-first**: 157 of the 158 tools work without an API key for their baseline path. Optional B

## 星数曲线

```mermaid
xychart-beta
    title "chadi0x/TheBigBrother 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 786 --> 804
    line [787, 790, 791, 793, 796, 795, 796, 798, 799, 801, 800, 801, 802, 803, 803]
```

2026-11-25 787 → 2026-12-24 803（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `3029d6bf0038` · [字段定义](../../DATASET.md)*
