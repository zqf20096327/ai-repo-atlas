# AlleyBo55/gocode

⭐ 48 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/AlleyBo55/gocode) · 个人维护

**Go 编写的开源终端 AI 编码 agent：单二进制、任意模型**

以单个约 8 MB Go 二进制分发的终端 AI 编码 agent，无 Python/Node 运行时依赖。提供 REPL/TUI 聊天、HTTP API server、MCP server（可接入 Cursor/VS Code/Kiro/Claude Desktop）及 REA 逆向工程模式。内置多 agent 编排（最多 5 个并发子 agent）、跨会话记忆与 idle 期整理的 dream 系统、LSP 与 AST-grep 工具、/plan 只读规划模式、--max-cost 花费上限与按模型成本账本。支持 4 个原生 provider、7 个代理服务与本地推理，共 200+ 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、零运行时依赖，go install 即可安装
- 11 个 provider 接入 200+ 模型，OpenRouter 单 key 可达全部
- 多 agent 编排：5 个并发子 agent、agent 间消息与模型路由/回退
- MCP server 模式可插入 Cursor/VS Code/Kiro/Claude Desktop

## 适用场景

- 终端里用本地模型（Ollama）跑编码 agent，无需账号和 API key
- 一个 OpenRouter key 在多个托管模型间切换做代码任务
- 把 agent 作为 MCP server 挂到现有 IDE 工作流中
- 对二进制/固件/APK 做授权范围内的逆向分析流水线

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: gocode, the open-source AI coding agent. One binary. Any model.
> L61: So gocode is an independent implementation in Go, inspired by the best ideas in terminal AI agents and written with
> L63: The result is a single binary of roughly 8 MB that starts in milliseconds, works with 200+ models across 11 provide

## 星数曲线

```mermaid
xychart-beta
    title "AlleyBo55/gocode 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-13", "2026-11-28", "2026-12-04"]
    y-axis "stars" 45 --> 50
    line [46, 48, 49, 48, 48]
```

2026-11-01 46 → 2026-12-04 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `119bc5cc2b4b` · [字段定义](../../DATASET.md)*
