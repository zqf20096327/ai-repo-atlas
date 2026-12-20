# Cloudgeni-ai/opengeni

⭐ 233 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Cloudgeni-ai/opengeni) · [官网](https://opengeni.ai/) · 组织维护

**给团队自托管共享 AI Agent 的运行时平台：审批、预算与持久会话**

Opengeni 是一个可在自有基础设施上部署的开源 agent 服务：为组织提供按团队隔离的工作区、持久可复放的服务端会话、逐工具的人工审批、加密凭据库、工作区级预算与共享知识库。会话在 Docker/Modal/云沙箱或登记的 Connected Machine 上运行，支持定时与事件驱动任务。部署依赖 Postgres、Temporal、NATS 与对象存储，模型接入支持按部署/组织/工作区配置。桌面端覆盖 macOS、Windows、Linux，另提供 SDK 与 React 组件做产品嵌入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个工具连接可设 Allow/Ask/Block，仅人可审批
- 会话在服务端运行，支持子 agent 分工与目标驱动长任务
- 凭据走加密库按引用调用，值不进入模型与日志
- 会话事件在 Postgres 中可精确复放，供审计使用

## 适用场景

- 团队共享的 agent 工作区，统一管理工具接入与预算
- 需要人工审批高风险操作的企业 agent 部署
- 定时或事件触发的自动化任务（周报、事件响应）
- 将 agent 会话能力嵌入自有产品（SDK/React 组件）

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The open-source agent harness your team runs on its own infrastructure.
> L24: Opengeni is the harness around the agent, and you run all of it. One deployment on your own Kubernetes, in the regi
> L43: - **Bring your own models.** OpenAI, Azure OpenAI, Anthropic Claude, OpenRouter, or any OpenAI-compatible server, s

## 星数曲线

```mermaid
xychart-beta
    title "Cloudgeni-ai/opengeni 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 224 --> 234
    line [225, 226, 228, 229, 230, 229, 230, 231, 230, 232, 233, 233]
```

2026-11-21 225 → 2026-12-20 233（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2f8726d5a985` · [字段定义](../../DATASET.md)*
