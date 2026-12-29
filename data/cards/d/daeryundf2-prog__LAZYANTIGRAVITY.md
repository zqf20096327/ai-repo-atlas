# daeryundf2-prog/LAZYANTIGRAVITY

⭐ 14 · TypeScript · 推送 2026-12-16 · [GitHub](https://github.com/daeryundf2-prog/LAZYANTIGRAVITY) · 个人维护 · 中文 README

**为 Antigravity/Gemini CLI 等环境提供确定性多智能体编排与维护自动化**

面向 agentic 编码环境的插件式编排框架，提供证据绑定的工作循环（/ulw 实现→测试→修复）、fail-closed 质量门、持久化工作记忆、token 鉴权 IPC 守护桥与 8 个捆绑本地 MCP 服务器（git、ast_grep、lsp、媒体转录等）。模型无关，针对 Google Antigravity / Gemini CLI 优化，并为 OpenAI Codex 提供扩展路径。安装后注册 6 个会话启动 hook，无需构建步骤。默认本地优先、遥测需显式 opt-in；文档坦承网络出口无运行时强制、符号索引为 regex 近似等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 证据绑定循环：完成声明须有文件校验和、exit-0 命令审计等证据，否则转入人工决策
- 8 个捆绑本地 MCP 服务器，含 whisper.cpp 本地转录与可选 gemini 后端
- 持久化记忆 facts.jsonl 与 shadow-git 会话快照、checkpoints 恢复
- 模型分层路由与 model-catalog.json 配置目录

## 适用场景

- 让编码 agent 的完成声明必须通过本地证据校验后才算通过
- 管理多智能体 CI/CD 流水线的检查点与恢复
- 在 Antigravity/Gemini CLI 中按角色配置多模型分层路由

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: > **Deterministic Multi-Agent Orchestration Framework & Maintainer Automation Layer**
> L10: Originating from concepts in lazycodex and Ouroboros, LAZYANTIGRAVITY provides a model-agnostic, developer-first or
> L93: - **15 components** — rules engine, active memory, quick-lane, adaptive reasoning, comment checker, LSP feedback, U

## 星数曲线

```mermaid
xychart-beta
    title "daeryundf2-prog/LAZYANTIGRAVITY 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `84dfa7d2d80f` · [字段定义](../../DATASET.md)*
