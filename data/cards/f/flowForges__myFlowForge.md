# flowForges/myFlowForge

⭐ 72 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/flowForges/myFlowForge) · [官网](https://myflowforge.wzcu.com) · 个人维护 · 中文 README

**一个 GUI 管理多端本机 CLI coding agent**

Electron 桌面与移动端应用，用于统一接入和操作本机已安装的 CLI coding agent（支持 14 个，含 Claude Code、Codex、Cursor、Gemini 等），不修改 agent 本体，使用用户自有账号。提供多端连接（局域网/SSH/端到端加密中转）、多模型讨论（只读）、多项目工作区（git worktree 与可自定义工作流）、Computer Use/Browser Use、MCP 服务器与技能管理等。前提是需先安装并登录至少一个对应 CLI。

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

- 直接调用本机 CLI 接入 14 个原生 agent，不修改 agent
- 桌面、Linux 服务端与 iOS/Android 多端互联（端到端加密中转可自部署）
- 最多 10 个模型只读讨论同一问题并输出共识与分歧
- 多项目工作区：独立 git worktree、可自定义审批工作流

## 适用场景

- 在一处 GUI 中管理多个本机 coding agent 会话
- 通过手机或机器人（钉钉/飞书/Telegram）远程连接桌面开发环境
- 多个项目用不同 agent 和模型并行开发
- 让多个模型就同一问题讨论并给出结论

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **多 Agent 管理 App，支持多端互相连接**
> L26: - 直接调用本机的 CLI，不修改 agent
> L28: - 支持 14 个 agent：Claude Code、Codex、Cursor、Gemini、qoder 等

## 星数曲线

```mermaid
xychart-beta
    title "flowForges/myFlowForge 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 58 --> 73
    line [59, 61, 63, 65, 66, 67, 71, 72, 72]
```

2026-12-03 59 → 2027-01-01 72（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a91b3aaf319d` · [字段定义](../../DATASET.md)*
