# JakeNesler/OpenProphet

⭐ 117 · JavaScript · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/JakeNesler/OpenProphet) · 个人维护

**自主运行的 AI 股票/期权交易代理，带实时 Web 面板**

OpenProphet 以心跳循环驱动 AI 代理自主交易：按市场阶段定时唤醒，通过 OpenCode 子进程调用 Claude 模型与 MCP 工具，执行查账户、扫描新闻、分析行情、下单等操作，结果经 SSE 实时推送至移动友好的 Web 面板（端口 3737）。含权限门控（禁下单/资产类别/0DTE/金额上限）、日亏损熔断、订单幂等与对账、多 Alpaca 账户热切换。依赖 Go 1.27.4、Node.js 22.13+、OpenCode CLI 与 Alpaca 账户，默认仅纸面交易，README 明确提示期权交易风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 心跳循环自主代理，代理可经 MCP 工具自我调整提示词、规则与心跳间隔
- 权限门控与日亏损熔断等交易安全机制
- Gemini 清洗 RSS 新闻 + 本地嵌入（384 维 sqlite-vec）的交易语义检索
- 45+ MCP 交易工具可脱离代理，供 Claude Code/Cursor 等 MCP 客户端手动使用

## 适用场景

- 用 Alpaca 纸面账户实验完全自主的 LLM 交易代理
- 通过 Web 面板实时观察代理的推理与下单过程
- 把交易 MCP 工具接入自己的 MCP 客户端做手动交易

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L27: OpenProphet is a fully autonomous trading harness that runs an AI agent on a heartbeat loop. The agent wakes up on 
> L39: 2. OpenCode subprocess spawns with Claude model + MCP tools

## 星数曲线

```mermaid
xychart-beta
    title "JakeNesler/OpenProphet 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 113 --> 118
    line [114, 115, 114, 116, 117, 116, 117, 117]
```

2026-10-28 114 → 2026-11-30 117（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `0e6d0efdde8d` · [字段定义](../../DATASET.md)*
