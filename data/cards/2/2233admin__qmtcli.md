# 2233admin/qmtcli

⭐ 18 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/2233admin/qmtcli) · 个人维护 · 中文 README

**给 AI Agent 和脚本提供 QMT A 股行情交易的 JSON CLI**

把券商 QMT/miniQMT 的 XtQuant SDK 包装成本地 JSON 命令行工具：60+ 条子命令覆盖环境诊断、行情查询、账户查询、带护栏的股票买卖与撤单；提供 capabilities/schema/examples 能力发现、rpc 单请求与 server 逐行 JSONL 模式，并通过 stdio MCP 服务把命令暴露给 Claude Code 等 Agent。不安装或启动 QMT 客户端本身，使用前需本机已安装并登录 QMT；测试 fake 掉 xtquant，CI 无需真实券商环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60+ 条 CLI 子命令，对照官方 xtdata/xttrader 文档逐条核对并每周自动检测文档漂移
- stdio MCP 服务把命令暴露为 MCP 工具，工具清单从 AGENT_CAPABILITIES 自动生成
- 下单护栏：价格/手数/金额上限校验、危险动作标记、不自动重试下单
- 任何能启动本地进程并交换 JSON 的运行时（Python/Rust/Go/Node/Shell/Agent）均可对接

## 适用场景

- 让 LLM Agent 直接查询 A 股行情、持仓并带护栏下单
- 用 Rust/Go/Node.js 写量化系统而不必起 Python 服务
- 在无 QMT 环境的 CI 里跑自动化测试

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L31: 给 QMT / XtQuant 装一层稳定的接口，让任何语言、任何 Agent 都能安全稳定的调用它。
> L134: - `mcp`：stdio MCP 服务，把 qmtcli 命令暴露成 MCP 工具，从 `AGENT_CAPABILITIES` 生成——见

## 星数曲线

```mermaid
xychart-beta
    title "2233admin/qmtcli 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-03 16 → 2027-01-02 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d7a9c9e59f7b` · [字段定义](../../DATASET.md)*
