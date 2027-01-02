# tetsuo-ai/agenc-core

⭐ 151 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tetsuo-ai/agenc-core) · [官网](https://get.agenc.ag) · 组织维护

**终端编码 agent CLI：接任意模型做规划、工具调用与自查**

TypeScript 编写的终端编码 agent，实现 `agenc` CLI：launcher 启动本地 daemon，daemon 管理会话、权限、provider 调用与命令执行，TUI、headless 模式、后台 agent 与消息网关（Telegram/Discord/Slack/WebChat）均为其客户端。内置 Bash、文件编辑、apply_patch、浏览器自动化、MCP 等工具，支持预算约束执行、权限沙箱与安全审计。需自带 provider API key，默认 xAI Grok；独立安装自带 Node 运行时，源码/npm 方式要求特定版本 Node 与 npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个内置 provider，默认 grok-4.6，可通过 Ollama/LM Studio 接本地模型
- 交互式 TUI 与 headless（`agenc -p`）双前端，后台 agent 可附接/恢复
- 内置工具：Bash、文件编辑、事务性 apply_patch、浏览器自动化、MCP 客户端与服务器
- 预算约束执行、分层权限与可选 OS 沙箱（bubblewrap/Landlock/Seatbelt）

## 适用场景

- 在终端里让 agent 查找并修复代码回归、运行测试直到通过
- 在脚本和 CI 中以 headless 模式执行编码任务
- 通过 Telegram/Discord/Slack 远程跟随后台 agent 进度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Our goal is to multiply model capability per dollar of inference. AgenC is an
> L14: AgenC Core is a coding agent for your terminal. It works with any model
> L38: daemon owns agent/session lifecycle, permissions, provider calls, and command

## 星数曲线

```mermaid
xychart-beta
    title "tetsuo-ai/agenc-core 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-21", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 146 --> 152
    line [147, 148, 147, 148, 149, 150, 149, 151, 151]
```

2026-12-04 147 → 2027-01-02 151（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `127cfbd5b655` · [字段定义](../../DATASET.md)*
