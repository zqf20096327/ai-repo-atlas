# AnCarsenat/minecode-mcp

⭐ 17 · Python · GPL-3.0 · 推送 2026-11-08 · [GitHub](https://github.com/AnCarsenat/minecode-mcp) · [官网](https://pypi.org/project/minecode-mcp/) · 个人维护

**为 Minecraft 数据包/模组开发 AI 助手提供版本精确数据的 MCP 服务器**

本地运行的 Model Context Protocol 服务器，通过 JSON-RPC over stdio 与 AI 客户端（如 Claude Desktop、VS Code Copilot）对接，注册 30 个工具。核心机制：先从 pack.mcmeta 检测目标版本，再提供版本间技术变更查询、基于 Brigadier 语法的命令用法与校验、数据包结构检查等，解决模型训练数据落后于游戏版本导致的语法错误。通过 pip/pipx/venv 安装，需 Python 3.10+，由客户端拉起运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- minecraft_start_session 从 pack.mcmeta 先检测目标版本再工作
- get_command_usage/validate_command 基于 Brigadier 语法提供命令用法与输出校验
- 注册 30 个工具、1 个 prompt、2 个资源，本地缓存上游数据
- wiki 工具声明仅覆盖最新版本并指出版本精确的替代工具

## 适用场景

- 让 AI 助手按目标游戏版本生成正确语法的 datapack 代码
- 校验 AI 产出的 Minecraft 命令是否符合指定版本语法
- 排查旧版数据包在新版本中静默失效的目录结构问题

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L15: MineCode is a **local** Model Context Protocol (MCP) server that gives AI assistants like **GitHub Copilot** and **
> L126: MineCode is an **MCP server**, not an app you sit in front of. It speaks JSON-RPC over stdin/stdout and is normall
> L146: [INFO] Registered 30 tools, 1 prompts, 2 resources

## 星数曲线

```mermaid
xychart-beta
    title "AnCarsenat/minecode-mcp 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-03 15 → 2027-01-01 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `35385a705711` · [字段定义](../../DATASET.md)*
