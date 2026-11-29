# myrialabs/clopen

⭐ 66 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/myrialabs/clopen) · [官网](https://clopen.myrialabs.dev) · 组织维护

**为 AI 编码 agent 提供统一工作区的 Web 平台**

以本地服务器形式运行（默认端口 9141）的 Web 工作区，聚合多种 AI 编码引擎的会话管理，并内置多标签终端、Git 管理、浏览器实时预览、数据库客户端（PostgreSQL/MySQL/SQLite/MongoDB/Redis）与手机/平板远程访问。通过 Skills、Commands、Subagents 与 MCP 连接器扩展各引擎；提供 Git 式检查点快照回滚、多账号切换、AES-256-GCM 加密的凭据存储。需 Bun.js 1.2.12+，引擎按需从设置面板安装到隔离目录，不捆绑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话切换 8 种 AI 引擎（Claude Code、Codex、Copilot、Qwen Code、Cline、Cursor 等）并支持每引擎多账号
- Git 式检查点：多分支撤销/重做与完整文件快照，不影响实际 git 历史
- 内置 MCP 集成面：浏览官方注册表、OAuth 连接、按引擎控制工具暴露
- 一次性链接/二维码将手机或平板接入同一工作区，聊天与终端实时同步

## 适用场景

- 在统一界面里管理多个 AI 编码引擎的会话与账号
- 从手机或平板远程查看和操作本地开发环境
- 在 AI 对话中随时回滚到之前的工作区快照

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: All-in-one workspace for AI coding agents — Claude Code, OpenCode, Codex, Copilot, Qwen Code, Pi, Cline, and Cursor
> L45: - **Multi-Engine Support** — Switch between Claude Code, OpenCode, Codex, GitHub Copilot, Qwen Code, Pi, Cline, and
> L56: - **Integrations** — Connect a third-party account once and every engine and project can use it. Credentials are se

## 星数曲线

```mermaid
xychart-beta
    title "myrialabs/clopen 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29"]
    y-axis "stars" 51 --> 67
    line [52, 53, 52, 65, 66, 66]
```

2026-10-27 52 → 2026-11-29 66（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0cf8c0b7f5b4` · [字段定义](../../DATASET.md)*
