# codeworksh/codework

⭐ 29 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/codeworksh/codework) · [官网](https://www.codework.sh) · 组织维护

**开源编码 agent CLI：在仓库或沙箱中运行 AI 编码会话**

Node.js/TypeScript 编写的开源编码 agent，CLI 名称 codework，可在本地仓库或隔离沙箱（daytona/vercel/memory/sqldb）中运行会话，支持任意模型并提供统一模型目录与订阅登录。由四个 npm 包组成：CLI、带持久会话的 agent 运行时 harness、插件 SDK、以及统一多 provider 的 LLM API 包 aikit；支持插件扩展工具、提示与 MCP server，会话状态存于本地数据库可按 ID 恢复，另有 server 模式供客户端接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 统一接入：OpenAI、Anthropic、Google、xAI、OpenRouter 等经 codework models 目录
- 本地或 daytona/vercel/memory/sqldb 沙箱运行会话
- 插件系统添加工具、提示段与 MCP server，按项目或全局安装
- 持久会话按 ID 恢复，server 模式管理会话与沙箱

## 适用场景

- 在命令行让 AI agent 检查并修复仓库中失败的测试
- 在隔离沙箱中运行编码任务
- 通过插件为 agent 添加自定义工具与 MCP server

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: An open-source coding agent for code & work: run sessions in your repo or an isolated sandbox, on any model, extend
> L24: codework run --provider openai --model gpt-6-luna "Inspect and fix the failing tests"
> L54: |`@codeworksh/aikit`|Unified multi-provider LLM API with streaming, tools, and usage.|

## 星数曲线

```mermaid
xychart-beta
    title "codeworksh/codework 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-06", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-22 26 → 2026-12-21 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `216d3291276f` · [字段定义](../../DATASET.md)*
