# AMRITO-KUNDU/llmscribe

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/AMRITO-KUNDU/llmscribe) · [官网](https://llmscribe.vercel.app) · 个人维护

**给 AI 编码 agent 的统一文件系统操作层：读、搜、改一体**

LLMScribe 以 MCP 服务器、CLI 和 Python 库三种形态提供同一套 14 个结构化文件操作（树形映射、字面搜索、按行读取、依赖追踪、Git diff、原子写入等），输出统一 JSON，跨 Linux/macOS/Windows 行为一致。面向需要以结构化方式读取和修改代码仓库的 AI 编码 agent 与其使用者。路径防护阻止越界访问，写入原子化，默认掩蔽密钥，本地运行无网络访问。核心包仅依赖 pathspec，MCP 服务器与框架适配器为可选 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个结构化操作在 MCP/CLI/Python 三种形态下行为一致，输出统一 JSON
- 双向依赖追踪支持 Python、JS/TS、Java、Go、Rust、C/C++
- 路径防护与原子写入，默认掩蔽 API 密钥等敏感信息
- 提供 LangChain、LlamaIndex、PydanticAI、smolagents 适配器

## 适用场景

- 让 Claude Code 或 Cursor 等 agent 结构化探索和修改代码仓库
- 控制 agent 的上下文窗口用量，只读取需要的文件片段
- 在脚本或 Python 程序中以 JSON 形式批量读取与分析项目文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **The filesystem layer for AI agents.**
> L19: An agent uses LLMScribe to read a project, search it, trace its dependencies and change it — with the same operatio
> L21: No AI, no embeddings, no ranking, no network access, no account. Apache-2.0.

## 星数曲线

```mermaid
xychart-beta
    title "AMRITO-KUNDU/llmscribe 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 64 --> 94
    line [66, 72, 74, 72, 71, 72, 75, 77, 80, 81, 82, 83, 84, 87, 88, 90, 88, 92, 92]
```

2026-11-19 66 → 2026-12-18 92（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `85923ab4bc55` · [字段定义](../../DATASET.md)*
