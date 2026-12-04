# Avazbek22/DevProjex

⭐ 51 · C# · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/Avazbek22/DevProjex) · [官网](https://github.com/Avazbek22/DevProjex) · 个人维护

**为 Claude Code 等 coding agent 提供低 token、脱敏代码上下文的 MCP 服务器**

DevProjex 由本地 MCP 服务器、桌面应用（Avalonia）、Terminal Workspace 与 CLI 组成，将代码库转为 token 高效的上下文供 AI agent 读取。默认提供 6 个只读工具（全量 9 个），包括代码搜索、基于真实 import 的依赖图、Git diff、大文件大纲分读、pack_context 按 max_tokens 打包；自动掩蔽 secrets 与可选 PII，Live Context 用勾选文件控制 agent 焦点，agent journal 记录会话读取内容。README 自报基准数据对比 Repomix 与 Claude Code 内置工具。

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

- 本地 MCP 服务器提供 6-9 个只读工具（搜索/依赖图/diff/打包），不改文件
- Secrets 与 PII 在所有导出与 MCP 响应中原位掩蔽
- Live Context：桌面应用勾选文件即时成为 agent 焦点
- 代码压缩保留签名、清空函数体，约 3× 缩小

## 适用场景

- 让 Claude Code/Codex/Cursor 通过 MCP 高效读取大型代码库
- CI 中检测 secrets 是否会泄漏进打包上下文
- 为 ChatGPT 等聊天模型准备脱敏的 code-to-prompt 输入
- 受限环境中替代远程索引/IDE 插件获取干净上下文

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L17: DevProjex is a local MCP server, desktop app, and CLI. It gives your coding agent code search, a dependency graph, 
> L84: * **MCP server:** six tools by default and all nine with `--tool-set full`, for any MCP client.
> L120: DevProjex ships a built-in **secure Model Context Protocol server**, on the official C# MCP SDK. It turns any loca

## 星数曲线

```mermaid
xychart-beta
    title "Avazbek22/DevProjex 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04"]
    y-axis "stars" 36 --> 52
    line [38, 39, 37, 40, 41, 43, 45, 46, 47, 48, 51, 51]
```

2026-11-01 38 → 2026-12-04 51（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `f298ba2ddf31` · [字段定义](../../DATASET.md)*
