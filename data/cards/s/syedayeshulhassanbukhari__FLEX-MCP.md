# syedayeshulhassanbukhari/FLEX-MCP

⭐ 3 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/syedayeshulhassanbukhari/FLEX-MCP) · [官网](https://syedayeshulhassanbukhari.github.io/sudo-ayesh/project/flex-mcp/) · 个人维护

**Windows 上连接 AI 应用与 Roblox Studio 的 MCP 服务器**

开源的 Roblox Studio MCP 服务器，面向 Windows，通过 54 个工具让 Claude、Codex、Cursor、VS Code 等 AI 应用读取和编辑脚本、搭建场景、试玩、截图。提供安装器或 npx 命令一次性配置 22 个 AI 应用并备份设置文件。机制上支持单次撤销全部 AI 改动、拒绝会导致编译失败的编辑、本地保管 API key。局限：仅支持 Windows，除 Claude Code 外其余应用仅写入配置未逐一测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 54 个工具连接 AI 应用与 Roblox Studio
- 一次配置 22 个 AI 应用并先备份各自设置文件
- 单次 Ctrl+Z 撤销 AI 全部改动；拒绝破坏编译的编辑
- API key 仅存本地，AI 不可见

## 适用场景

- 让 Claude Code 等助手批量查找并解释 Studio 中的脚本
- 通过对话添加功能按钮并自动试玩验证
- 从 Blender 请求导入模型到 Studio

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: FLEX Roblox MCP (FLEX MCP for short) is a free, open-source MCP server for Windows that connects AI apps to Roblox S
> L19: It sets up Claude Code and Desktop, Codex, Cursor, VS Code, Antigravity, Gemini CLI, Windsurf, Copilot CLI, OpenCod

## 星数曲线

```mermaid
xychart-beta
    title "syedayeshulhassanbukhari/FLEX-MCP 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e865082304f3` · [字段定义](../../DATASET.md)*
