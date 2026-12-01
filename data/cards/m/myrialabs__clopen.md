# myrialabs/clopen

⭐ 66 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/myrialabs/clopen) · [官网](https://clopen.myrialabs.dev) · 组织维护

**面向 AI 编程代理的一体化工作区**

为多种 AI 编程引擎（Claude Code、OpenCode、Codex、Copilot、Qwen Code、Pi、Cline、Cursor）提供统一工作区：聊天、终端、Git 管理、浏览器预览、数据库客户端与远程访问集成在一处，支持按会话切换引擎与多账号，并提供 Skills、Subagents、Commands 与 MCP 连接器扩展。基于 Bun.js 运行，通过 npm 安装或 Docker 部署，要求本机已装或按需安装至少一个受支持的 AI 引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎/多账号支持，按会话切换 Claude Code 等引擎
- 集成终端、Git 管理、浏览器预览与数据库客户端
- 基于 git 式快照的多分支撤销/重做检查点
- 手机/平板远程访问，多设备实时同步

## 适用场景

- 在同一界面里管理多个 AI 编程引擎和账号
- 从手机或平板远程查看和操作开发工作区
- AI 对话出错时回滚到任意检查点

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: All-in-one workspace for AI coding agents — Claude Code, OpenCode, Codex, Copilot, Qwen Code, Pi, Cline, and Cursor
> L45: - **Multi-Engine Support** — Switch between Claude Code, OpenCode, Codex, GitHub Copilot, Qwen Code, Pi, Cline, and

## 星数曲线

```mermaid
xychart-beta
    title "myrialabs/clopen 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-26", "2026-12-01"]
    y-axis "stars" 51 --> 67
    line [52, 53, 52, 65, 66, 66]
```

2026-10-29 52 → 2026-12-01 66（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d9a0708cb79b` · [字段定义](../../DATASET.md)*
