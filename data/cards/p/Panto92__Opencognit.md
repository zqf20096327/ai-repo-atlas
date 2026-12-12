# Panto92/Opencognit

⭐ 160 · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/Panto92/Opencognit) · [官网](https://opencognit.com) · 组织维护

**在桌面窗口统一编排多个编码 CLI agent**

Electron 桌面应用，将 Claude Code、Codex、Gemini CLI、Kimi、Hermes 等编码 CLI 以真实 PTY 会话并排运行，支持一个 agent 编排其他 agent（分配编号任务与文件集合）、shell 命令守卫规则与提交密钥扫描、文件读写实时图谱、会话恢复与检查点、按日/模型/项目统计 token 用量。为所有 agent 提供统一的 AGENTS.md、MCP 服务器与 A-D 分级 harness。依赖用户已有的各 CLI 订阅，本地运行无遥测。免费版支持 4 个并发会话，完整版 69 欧元买断。原开源平台已停续，代码保留在 legacy 分支。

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

- 多 CLI agent 并排会话，支持 agent 间任务编排与文件隔离
- 统一 harness：AGENTS.md、MCP 服务器与 A-D 分级检查
- shell 命令守卫（block/ask/warn）与提交前密钥扫描
- 本地日志统计各 CLI token 用量，无遥测

## 适用场景

- 同时管理多个编码 CLI agent 的会话
- 让一个 agent 编排其他 agent 分工完成任务
- 在 agent 执行 shell 命令前按规则审批拦截

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run Claude Code, Codex, Gemini CLI, Kimi and Hermes side by side, let one of them orchestrate the others, and have e
> L27: - **Many agents, one place.** Real PTY sessions for each CLI, in a focus view or a grid. Several logins per CLI (wo
> L34: ## One harness for every agent

## 星数曲线

```mermaid
xychart-beta
    title "Panto92/Opencognit 星数(近 11 点)"
    x-axis ["2026-10-18", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 36 --> 171
    line [47, 49, 50, 51, 55, 56, 104, 108, 109, 110, 160]
```

2026-10-18 47 → 2026-12-12 160（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `11436a2609a7` · [字段定义](../../DATASET.md)*
