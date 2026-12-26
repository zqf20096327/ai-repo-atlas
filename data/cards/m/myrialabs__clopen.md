# myrialabs/clopen

⭐ 77 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/myrialabs/clopen) · [官网](https://clopen.myrialabs.dev) · 组织维护

**面向 AI 编码 agent 的一体化工作区，统一管理多引擎会话**

以 Bun.js 运行的自托管工作台，将 AI 编码引擎（Claude Code、OpenCode、Codex、Copilot、Qwen Code、Pi、Cline、Grok Build）的会话与终端、git 管理、浏览器预览、数据库客户端整合在同一界面，支持从手机/平板等设备远程访问。提供多引擎多账号切换、git 式 checkpoint 回滚、MCP 连接器统一管理与 Skills/Subagents 同步。依赖 Bun.js v1.2.12+，AI 引擎本身不捆绑，按需从 Stack 面板安装并各自登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 AI 编码引擎按会话切换，每个引擎支持多账号管理
- git 式 checkpoint：多分支撤销/重做，回滚对话而不动真实 git 历史
- 完整 MCP 接入面：官方注册表浏览、OAuth 连接、按引擎控制工具暴露
- 终端、git、浏览器预览、数据库客户端（PostgreSQL/MySQL/SQLite/MongoDB/Redis）集成

## 适用场景

- 在同一界面管理多个 AI 编码引擎的日常开发会话
- 在手机或平板上远程查看和继续本机的 AI 对话与终端
- 为团队统一管理各引擎的第三方账号凭据与 MCP 连接器
- 用 checkpoint 回滚 AI 修改而保持 git 历史不变

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: All-in-one workspace for AI coding agents — Claude Code, OpenCode, Codex, Copilot, Qwen Code, Pi, Cline, and Grok B
> L45: - **Multi-Engine Support** — Switch between Claude Code, OpenCode, Codex, GitHub Copilot, Qwen Code, Pi, Cline, and
> L56: - **Integrations** — Connect a third-party account once and every engine and project can use it. Credentials are se

## 星数曲线

```mermaid
xychart-beta
    title "myrialabs/clopen 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 65 --> 78
    line [66, 67, 68, 69, 74, 76, 77]
```

2026-11-27 66 → 2026-12-26 77（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `62ca4daf09da` · [字段定义](../../DATASET.md)*
