# AMRITO-KUNDU/llmscribe

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/AMRITO-KUNDU/llmscribe) · [官网](https://llmscribe.vercel.app) · 个人维护

**为 AI coding agent 提供跨平台结构化文件系统操作的 MCP 服务器**

LLMScribe 将 ls/find/grep/cat 等面向人的 shell 操作替换为 14 个结构化文件系统操作，输出统一 JSON，在 Linux/macOS/Windows 上行为一致。以 MCP 服务器、CLI 和 Python 库三种形态从同一核心提供，支持任意 MCP 客户端。本地运行、无网络访问、默认遮蔽密钥，写入经路径守卫与原子操作保护。核心包仅依赖 pathspec，MCP 服务器与框架适配器为可选 extras。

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

- 14 个操作覆盖 map/search/read/依赖追踪/diff/写入，三端形态一致
- 确定性 JSON 输出，本地运行、无遥测、无账号
- 路径守卫与原子写入，编辑为精确字符串替换
- 可选适配器接入 LangChain、LlamaIndex、PydanticAI、smolagents

## 适用场景

- 让 MCP 客户端中的 agent 结构化读取与修改代码库
- 控制大仓库场景下进入上下文窗口的内容量
- 在 CI 或脚本中用 CLI 以 JSON 形式检索项目信息

## 场景标签

 · 领域:开发者工具/AI agent 基础设施

## 证据(README 行号)

> L16: **The filesystem layer for AI agents.**
> L18: An agent uses LLMScribe to read a project, search it, trace its dependencies and change it — with the same operatio
> L22: Works with any MCP client — Claude Code, Cursor, VS Code, Zed and the rest — plus `pip install` and a desktop app f

## 星数曲线

```mermaid
xychart-beta
    title "AMRITO-KUNDU/llmscribe 星数(近 21 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 38 --> 87
    line [42, 44, 47, 50, 53, 55, 60, 64, 66, 72, 74, 72, 71, 72, 75, 77, 80, 81, 82, 83, 83]
```

2026-11-10 42 → 2026-12-06 83（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `36ea70f1aa4f` · [字段定义](../../DATASET.md)*
