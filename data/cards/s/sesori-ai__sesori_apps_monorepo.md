# sesori-ai/sesori_apps_monorepo

⭐ 149 · Dart · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/sesori-ai/sesori_apps_monorepo) · [官网](https://sesori.com) · 组织维护

**在电脑上通过一个聊天入口编排运行多个 AI 编码 agent 的工具**

Sesori 是一个 agent 编排工具：用户在一个聊天窗口发出指令，它在自己的电脑上创建并管理多个 AI agent，agent 运行于用户已安装或由 Bridge 安装的编码助手（Claude Code、Codex、OpenCode 等）。核心机制包括统一收件箱、定时任务与日历、自动 check-in 推进、PR 跟踪、MCP 服务器共享，手机与电脑经端到端加密中继通信。需要所选 AI 工具的账户或订阅；Sesori 本身免费，Bridge 与客户端协议为 source-available（FSL-1.1-ALv2）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个聊天入口创建、暂停、恢复多个 agent，各含独立任务清单与技能
- 支持 12 种编码助手接入（ACP/原生协议），可同时运行多个
- 手机与电脑间 X25519 + XChaCha20-Poly1305 端到端加密中继
- MCP 服务器配置一次，全部 agent 共用

## 适用场景

- 从手机查看和回复电脑上 agent 的提问与待办
- 让多个编码 agent 同时处理不同开发任务并跟踪 PR
- 按日程或检查结果自动运行周期性工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A team of AI agents on your computer, run through one chat.
> L8:  It runs on Claude Code, Codex, OpenCode and more, on your own computer. Use it from desktop, iPhone and Android.
> L95: Sesori and its agents run on your computer, on the AI tools you choose. The Bridge connects them to your phone. The

## 星数曲线

```mermaid
xychart-beta
    title "sesori-ai/sesori_apps_monorepo 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-25", "2026-12-31"]
    y-axis "stars" 143 --> 150
    line [144, 145, 146, 147, 148, 149, 149]
```

2026-12-01 144 → 2026-12-31 149（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9084a5845f20` · [字段定义](../../DATASET.md)*
