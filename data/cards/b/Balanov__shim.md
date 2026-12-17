# Balanov/shim

⭐ 87 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Balanov/shim) · [官网](https://balanov.pro/shim/) · 个人维护

**面向终端用户的本地优先 AI 命令行工具，统一接入模型、MCP 与技能**

用 Go 编写的单二进制 CLI harness：用户通过自然语言或完整 CLI 管理与使用模型、MCP 服务器和 Agent Skills。关键机制包括：本地小模型作为命令路由器，把自然语言翻译进白名单命令且变更操作需确认；原生 OpenAI 兼容与 Anthropic 适配器及多家预设；SKILL.md 惰性加载；默认 ask 权限模式。零运行时依赖，不含 TUI、遥测与模型权重；自称非 OS 沙箱，不可信负载需容器或虚拟机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一静态二进制，零依赖，仅用 Go 标准库
- 自然语言经白名单路由为 CLI 命令，变更操作需确认
- 支持 MCP（stdio 与 Streamable HTTP）与 SKILL.md 技能同会话使用
- 本地优先：可对接 Ollama、LM Studio、llama.cpp 等本地模型服务

## 适用场景

- 在终端里用自然语言驱动模型完成编码类任务
- 本地离线环境下接入自己的模型与 MCP 工具
- 给多个模型 API 和技能做统一的命令行管理

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L1: SHIM — any model, any tool, just type. One small adapter between the terminal, models, MCP, Skills and tools.
> L21: - One command line for models, MCP servers and Agent Skills.

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/shim 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-12", "2026-12-17"]
    y-axis "stars" 75 --> 203
    line [193, 94, 88, 85, 87, 87]
```

2026-11-18 193 → 2026-12-17 87（-106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `fc094880baa3` · [字段定义](../../DATASET.md)*
