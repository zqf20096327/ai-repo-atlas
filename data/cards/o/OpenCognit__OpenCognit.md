# OpenCognit/OpenCognit

⭐ 178 · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/OpenCognit/OpenCognit) · [官网](https://opencognit.com) · 组织维护

**本地一窗口并排运行多个编程 agent 的桌面编排器**

Electron 桌面应用，把 Claude Code、Codex、Gemini CLI、Kimi、Hermes 等编程 CLI 并排运行在同一窗口，使用用户已有的订阅。在其上叠加统一 harness：共享 AGENTS.md、MCP 服务器与守护栏，并对配置给出 A–D 评级提示问题项。提供 Grid（真实终端并排）、Orchestrator（按目标分派任务）、Control room、Guardrails 与 token 用量统计。本地运行，无云、无账号、无遥测；免费版限 4 agent 与 2 项目，完整版 €69 一次性买断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个窗口并排运行 Claude Code、Codex、Gemini CLI、Kimi、Hermes
- 统一 harness：共享 AGENTS.md、MCP 服务器与守护栏，并输出 A–D 评级
- Orchestrator 按目标分派工作，限额触发时由另一 agent 接管
- 本地运行，无云、无账号、无遥测，从本地日志统计各 CLI 的 token 用量

## 适用场景

- 在多个编程 CLI 之间并行工作并保持同一套项目指令
- 用守护栏审批高风险 shell 命令或切换自主模式
- 按项目视图查看各 agent 的任务、结果与冲突
- 从本地日志统计各编程 CLI 的 token 消耗

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run Claude Code, Codex, Gemini CLI, Kimi and Hermes side by side — locally, with the subscriptions you already have.
> L26: Every coding CLI brings its own instructions, tools and approvals. OpenCognit puts **one harness** on top:

## 星数曲线

```mermaid
xychart-beta
    title "OpenCognit/OpenCognit 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 196
    line [4, 160, 179, 178, 178]
```

2026-11-30 4 → 2026-12-17 178（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `cab0b992675c` · [字段定义](../../DATASET.md)*
