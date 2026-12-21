# mdiri-ai/SoduWork

⭐ 10,437 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mdiri-ai/SoduWork) · [官网](https://www.soduwork.ai) · 组织维护 · 中文 README

**面向团队与 agent 的自托管多 harness 多 agent 协作引擎**

SoduWork 以共享 issue 池组织请求、执行、审查与复用：用户提出请求，AI 补充验收标准，执行 agent 完成工作，另一个 harness 上的 AI 做独立审查，最后由人签收。支持 7 种 harness（Pi 内置，OpenCode、DeepSeek/Qwen/Kimi/Codex 等按需经适配器或 ACP 接入），可在会话中切换并保留历史；已验证的聊天可存为插件，经审查后分享给团队。提供源码启动、桌面安装包与 Docker 团队部署，MIT 许可，目前处于公开 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 7 种 harness 接入，含 Pi 内置与 ACP 协议声明接入
- 独立 AI 审查 + 人工签收的验收交付机制
- 插件经审查、授权与撤销的团队共享体系
- 角色、用量、成本与审计日志治理，支持自托管

## 适用场景

- 一个人把请求放入池子，让多个 agent 排队完成并只做签收
- 把个人调好的任务方法存成插件发布给团队复用
- 管理者发起请求，AI 补全验收标准并路由给成员或 agent
- 在会话中切换 harness/模型而不丢失历史与工作目录

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: ## The AI-native engine for teams and their agents
> L167: A harness is the agent runtime that does the work. It is not the model. SoduWork connects every harness through on
> L89: The first run installs dependencies, then starts the Hub, the admin console and the desktop client on this computer

## 星数曲线

```mermaid
xychart-beta
    title "mdiri-ai/SoduWork 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 5997 --> 10958
    line [6410, 6810, 7051, 8114, 8229, 8749, 8930, 9088, 9418, 9550, 9798, 9954, 10100, 10208, 10278, 10396, 10459, 10490, 10515, 10545, 10440, 10466, 10480, 10499, 10443, 10437]
```

2026-11-22 6,410 → 2026-12-21 10,437（+4,027）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6145609164d5` · [字段定义](../../DATASET.md)*
