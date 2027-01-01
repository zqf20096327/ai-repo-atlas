# mochow13/keen-code

⭐ 93 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mochow13/keen-code) · [官网](https://mochow13.github.io/keen-code/) · 个人维护

**面向开发者的终端编码 agent：把上下文当预算管理**

用 Go 编写的单二进制 CLI 编码 agent，以跨回合上下文精简为核心机制：默认在回合间仅保留有界的 TurnMemory 摘要而非原始工具输出，可用 /tool-history 切换完整保留；MCP 服务器映射为按需加载 schema 的技能，12 个内置工具配合技能、子代理与权限系统扩展。支持多提供商接入与自带 API key，可选任务分类器按复杂度路由到不同模型，并提供对抗式第二模型评审、会话恢复、上下文压缩与 headless 运行模式。通过 npm 或安装脚本分发。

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

- 跨回合 TurnMemory 摘要机制，/tool-history 可切换完整保留
- MCP 服务器生成按需加载 schema 的技能（mcp:<server>）
- 可选 Jev 分类器按 simple/standard/complex 分层路由模型
- 12 个内置工具、子代理（最多 10 个并行 delegate_task）与权限系统

## 适用场景

- 在终端里让 AI agent 读写文件、跑命令完成编码任务
- 控制长会话的 token 消耗，只保留模型决策所需上下文
- 按任务复杂度自动路由到廉价或旗舰模型
- 接入 MCP 服务器扩展工具而无需把 schema 塞进每条 prompt

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Keen Code is the terminal coding agent that treats context as a budget.**
> L16: Keen Code is open source (MIT), written in Go as a single binary, and works with your own keys across Anthropic, Op
> L45: - **12 built-in tools** — `read_file`, `write_file`, `edit_file`, `memory_write`, `glob`, `grep`, `bash`, `web_fetc

## 星数曲线

```mermaid
xychart-beta
    title "mochow13/keen-code 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 91 --> 96
    line [95, 94, 95, 94, 93, 92, 93, 93]
```

2026-12-02 95 → 2027-01-01 93（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `95e16db5c01f` · [字段定义](../../DATASET.md)*
