# AMRITO-KUNDU/llmscribe

⭐ 81 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/AMRITO-KUNDU/llmscribe) · [官网](https://llmscribe.vercel.app) · 个人维护

**给 AI 编码 agent 提供统一文件系统操作的 MCP 服务器/CLI/库**

LLMScribe 为 AI 编码 agent 提供替代 shell 命令的结构化文件系统接口：14 个操作覆盖项目树映射、字面量搜索、按行读取、批量读取、依赖追踪、Git diff 与文件写入/编辑/移动/删除，输出确定性 JSON，跨 Linux/macOS/Windows 一致。以 MCP 服务器、命令行工具和 Python 库三种形态从同一核心提供，支持 pip 安装、Windows EXE 与桌面 GUI。无网络访问、无遥测；写入有路径防护，默认掩蔽密钥；diff 功能需要 Git。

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

- 14 个结构化操作在 MCP/CLI/Python 三形态下行为一致
- 读写一体，写入经路径防护且原子执行，编辑为精确字符串替换
- 依赖图支持 Python/JS/TS/Java/Go/Rust/C/C++ 导入与反向依赖
- 本地运行：无网络访问、无账号、无遥测，默认掩蔽密钥

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端以结构化方式探索和修改代码库
- 在大仓库中用 map→search→read 流程控制上下文窗口占用
- 在脚本或 Python 程序中做跨平台的代码搜索与依赖分析

## 场景标签

 · 领域:开发者工具/AI agent 基础设施

## 证据(README 行号)

> L16: **The filesystem layer for AI agents.**
> L18: An agent uses LLMScribe to read a project, search it, trace its dependencies and change it — with the same operatio
> L20: No AI, no embeddings, no ranking, no network access, no account. Apache-2.0.

## 星数曲线

```mermaid
xychart-beta
    title "AMRITO-KUNDU/llmscribe 星数(近 19 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 39 --> 84
    line [42, 44, 47, 50, 53, 55, 60, 64, 66, 72, 74, 72, 71, 72, 75, 77, 80, 81, 81]
```

2026-11-10 42 → 2026-11-30 81（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ebefbed296d4` · [字段定义](../../DATASET.md)*
