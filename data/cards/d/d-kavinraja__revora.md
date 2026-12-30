# d-kavinraja/revora

⭐ 142 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/d-kavinraja/revora) · [官网](https://revora-pr.vercel.app/) · 个人维护

**自托管的仓库级 AI 代码审查平台，供团队审查 PR**

自托管、自带密钥（BYOK）的 AI 代码审查平台：每次 PR 时克隆仓库，构建全仓库索引（8 类代码图与仓库情报分析），检索与 diff 相关文件并压缩进预算化提示词后调用用户配置的 LLM，再由验证引擎对发现逐条复核、去重、分级后发布到 GitHub。栈为 FastAPI + Next.js + SQLite/PostgreSQL，提供 Docker Compose 与无 Docker 启动器两种部署路径；另含临时/持久 AI 聊天工作台、kLLM 本地推理与可选 kLLM Cloud 中继、管理控制台。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全仓库索引：8 类代码图（import/call/module/file/API/config/DB/test）加仓库情报分析
- 验证引擎对模型发现逐条复核、去重、分级后再发布
- BYOK：经 LiteLLM 路由接入多家 provider，执行上下文运行中不可切换
- 上下文工程管线：多路检索回退链、分阶段压缩、4k–128k token 预算

## 适用场景

- 让 AI 基于仓库上下文审查团队的 PR
- 在本地/内网自托管，数据与密钥由自己掌控
- 用本地 kLLM 推理做代码审查与 AI 聊天

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  Self-hosted AI code review that indexes your whole repo before commenting on your PR.
> L36: Revora is **self-hosted** and **bring-your-own-key**: you run the stack (Docker Compose or the
> L65: - **Bring your own key** across Gemini, OpenAI, Claude, DeepSeek, Groq, NVIDIA NIM, OpenRouter, TrustedRouter, Cohe

## 星数曲线

```mermaid
xychart-beta
    title "d-kavinraja/revora 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 154
    line [14, 15, 35, 73, 86, 95, 109, 116, 126, 131, 135, 137, 142, 141, 139, 137, 139, 140, 141, 142, 141, 142, 142]
```

2026-12-01 14 → 2026-12-30 142（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `86a68a4341bf` · [字段定义](../../DATASET.md)*
