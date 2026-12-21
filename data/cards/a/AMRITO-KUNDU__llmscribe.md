# AMRITO-KUNDU/llmscribe

⭐ 94 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/AMRITO-KUNDU/llmscribe) · [官网](https://llmscribe.vercel.app) · 个人维护

**为 AI 编码 agent 提供统一安全文件系统接口的 MCP 服务器**

LLMScribe 将 AI 编码 agent 通常依赖的 shell 文件操作（ls/grep/cat）替换为十四个结构化操作：项目树映射、字面搜索、按行读取、依赖追踪、Git diff、文件写入与编辑等，输出为确定性 JSON，在 Linux/macOS/Windows 行为一致。提供 MCP 服务器、CLI、Python 库三种形态，写入路径有路径防护、原子写入与密钥遮蔽。无网络访问、无嵌入、无排序。核心包仅依赖 pathspec，MCP 服务器与框架适配器为可选 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十四个操作在 MCP 服务器、CLI、Python 库三形态中保持一致
- 确定性 JSON 输出，跨 Linux/macOS/Windows 一致
- 路径防护与原子写入，默认遮蔽 API 密钥等敏感信息
- 可选 extras 提供 LangChain/LlamaIndex/PydanticAI/smolagents 适配器

## 适用场景

- 让 Claude Code、Cursor 等 agent 以结构化方式读取和修改代码库
- 为 agent 提供依赖追踪与 Git diff 等 shell 之外的仓库操作
- 在 agent 工作流中控制上下文窗口用量（--depth/--lines 截断上报）

## 场景标签

 · 领域:开发者工具/AI agent 基础设施

## 证据(README 行号)

> L17: **Repository infrastructure for AI coding agents.**
> L37: An MCP server, a command line tool and a Python library from one core. Works with any MCP client — Claude Code, Cur
> L91: - **Local-only**: no network access, no hosted service, no telemetry.

## 星数曲线

```mermaid
xychart-beta
    title "AMRITO-KUNDU/llmscribe 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 69 --> 96
    line [72, 71, 72, 75, 77, 80, 81, 82, 83, 84, 87, 88, 90, 88, 92, 93, 94, 94]
```

2026-11-22 72 → 2026-12-21 94（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `1ee06488e4fd` · [字段定义](../../DATASET.md)*
