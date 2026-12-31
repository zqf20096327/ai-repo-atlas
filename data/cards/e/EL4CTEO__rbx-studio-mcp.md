# EL4CTEO/rbx-studio-mcp

⭐ 34 · Luau · MIT · 推送 2026-12-28 · [GitHub](https://github.com/EL4CTEO/rbx-studio-mcp) · [官网](https://www.npmjs.com/package/@el4cteo/rbx-studio-mcp) · 个人维护

**MCP 服务器：让 AI agent 读取、编辑、试玩 Roblox Studio 工程**

面向 Roblox 开发者的 MCP 服务器，由 Studio 插件与本地服务器组成，向 Claude Code、Codex CLI、Cursor 等 31 类 coding agent 暴露 35 个工具：读取场景树、编辑脚本、创建实例、试玩、截图、运行 Luau 等。写操作经脚本编辑器进行且带 rev 校验，批量编辑一次 Ctrl+Z 回滚；sync 命令将脚本镜像到文件夹供 agent 用自身文件工具编辑后回推。可选 Open Cloud 集成需 API key。npm 安装，支持 Windows 与 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个工具覆盖读取、脚本编辑、实例操作、试玩调试与截图
- editor-safe 脚本写入：经脚本编辑器、rev 校验拒绝过期编辑
- sync 双向镜像脚本到本地文件夹，支持 luau-lsp 语法/类型检查
- Studio 内置控制台面板可运行 PATH 上的 31 种 coding agent

## 适用场景

- 让 Claude Code/Cursor 等 agent 直接操作我的 Roblox Studio 工程改脚本、搭场景
- 在 Studio 试玩运行时用 agent 调试 UI、碰撞与性能
- 把脚本同步到本地文件夹用习惯的编辑器开发，再回推 Studio
- 通过 Open Cloud 上传资源、读写线上数据

## 场景标签

 · 领域:游戏开发/AI agent 工具链

## 证据(README 行号)

> L9: Free, open-source MCP server that lets an AI agent drive Roblox Studio: read your place, edit scripts, build, playte
> L159: - **Agents in Studio:** `chat on` sends what you type to a coding agent on your PATH (31 supported: Claude Code, C
> L168: The server is Rust (`server/`, toolchain pinned to 1.100.0); the plugin is Luau (`plugin/`).

## 星数曲线

```mermaid
xychart-beta
    title "EL4CTEO/rbx-studio-mcp 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 20 --> 35
    line [21, 22, 23, 24, 25, 26, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 34]
```

2026-12-02 21 → 2026-12-31 34（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cb535289fbca` · [字段定义](../../DATASET.md)*
