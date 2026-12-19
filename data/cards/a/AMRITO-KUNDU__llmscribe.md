# AMRITO-KUNDU/llmscribe

⭐ 94 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/AMRITO-KUNDU/llmscribe) · [官网](https://llmscribe.vercel.app) · 个人维护

**给 AI 编码 agent 提供跨平台结构化文件系统接口的 MCP 服务器**

LLMScribe 把 AI coding agent 通常依赖 shell（ls/grep/cat）访问代码库的方式替换为 14 个结构化操作：项目树映射、字面量搜索、按行范围读取、双向依赖追踪、Git diff、原子写入与精确字符串编辑，全部输出 JSON 且跨 Linux/macOS/Windows 行为一致。同一核心以 MCP 服务器、CLI 和 Python 库三种形式提供，另有 Windows 桌面应用。写入经过路径守卫，默认掩码密钥、遵循 .gitignore、本地运行无网络访问。核心包仅依赖 pathspec，MCP 服务器与框架适配器为可选 extra。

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

- 14 个结构化工具在 MCP/CLI/Python 三种形式下行为一致，输出确定性 JSON
- 读写同路径守卫：禁止绝对路径/.. /symlink，写入原子化，edit 为精确字符串替换
- Python/JS/TS/Java/Go/Rust/C/C++ 的导入与反向依赖图
- 本地运行：无网络、无遥测，密钥默认掩码

## 适用场景

- 让 Claude Code/Cursor 等 agent 以结构化方式探索和检索大型代码库
- 通过 map→search→read 工作流控制 agent 的上下文窗口消耗
- 在 CLI 或 Python 中做代码搜索与依赖追踪

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L17: **The filesystem layer for AI agents.**
> L29: An MCP server, a command line tool and a Python library from one core, plus a desktop app for Windows. Works with a
> L41: LLMScribe replaces that with fourteen structured operations that behave the same everywhere:

## 星数曲线

```mermaid
xychart-beta
    title "AMRITO-KUNDU/llmscribe 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 69 --> 95
    line [72, 74, 72, 71, 72, 75, 77, 80, 81, 82, 83, 84, 87, 88, 90, 88, 92, 93]
```

2026-11-20 72 → 2026-12-19 93（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `19b51c2c37ba` · [字段定义](../../DATASET.md)*
