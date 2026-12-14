# Balanov/shim

⭐ 87 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Balanov/shim) · [官网](https://balanov.pro/shim/) · 个人维护

**面向终端用户的本地优先自然语言 AI CLI 工具**

Shim 是一个 Go 编写的本地优先 AI harness，把终端、模型 API、MCP 服务器和 Agent Skills 接到同一条命令行上。用户可用自然语言（英语/俄语离线短语或本地路由模型）生成白名单内的管理命令，变更类命令需确认；也提供完整脚本化 CLI。单一静态二进制、仅用 Go 标准库、无遥测；模型 API key 只从环境变量读取，会话以 JSONL 存储。注意：它本身不是推理引擎，也不含 OS 沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一静态二进制，零依赖，无 TUI/守护进程/数据库
- 自然语言经本地路由模型转成白名单命令，变更操作需确认
- 支持 MCP（stdio 与 Streamable HTTP）与按需加载的 SKILL.md 技能
- OpenAI 兼容与 Anthropic 适配器及多种托管/本地服务预设

## 适用场景

- 在终端用一条命令行接入多种模型 API 和本地模型
- 为模型会话挂载 MCP 服务器与技能文件
- 离线环境下配合 Ollama 等本地推理服务使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: SHIM — any model, any tool, just type. One small adapter between the terminal, models, MCP, Skills and tools.
> L21: - One command line for models, MCP servers and Agent Skills.
> L128: “Any model” means any model exposed through a supported HTTP API. GGUF and other local weights run through Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/shim 星数(近 7 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-12", "2026-12-14"]
    y-axis "stars" 75 --> 203
    line [192, 193, 94, 88, 85, 87, 87]
```

2026-11-15 192 → 2026-12-14 87（-105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1363acb93284` · [字段定义](../../DATASET.md)*
