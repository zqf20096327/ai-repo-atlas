# d-kavinraja/revora

⭐ 142 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/d-kavinraja/revora) · [官网](https://revora-pr.vercel.app/) · 个人维护

**自托管 AI 代码审查平台：先建全仓库索引再评审 PR**

自托管的拉取请求 AI 审查平台：每次 PR 时克隆仓库、构建包含 8 类代码图与 17 个检测器的全仓库索引，检索与 diff 相关的文件并按 token 预算压缩进提示词后调用 LLM，再由验证引擎将每条发现与实际代码核对、去幻觉、去重、按严重度排序后才发布到 GitHub。采用 bring-your-own-key 模式，支持 Docker Compose 与免 Docker 启动器两种部署路径，数据默认存于本地 SQLite/JSON，PostgreSQL 与 Redis 为可选。另含临时/持久 AI 聊天工作台与 kLLM 本地推理管理。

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

- 全仓库索引：8 类代码图 + 17 个仓库智能检测器
- 验证引擎在发布前逐条核对 AI 发现，不可解析的响应不产生 APPROVE
- BYOK 经 LiteLLM 路由接入多家提供商，支持自定义 OpenAI 兼容 base_url
- kLLM 本地推理与可选的 kLLM Cloud 中继池

## 适用场景

- 为自托管仓库的每个 PR 生成带仓库上下文的审查意见
- 本地连接代码检出、不经过 GitHub 直接发起审查
- 通过管理控制台统一管理多家 LLM 的 API 密钥、模型与路由

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  Self-hosted AI code review that indexes your whole repo before commenting on your PR.
> L29: Most AI review bots see only the diff. Revora is built around the idea that useful review
> L65: - **Bring your own key** across Gemini, OpenAI, Claude, DeepSeek, Groq, NVIDIA NIM, OpenRouter, Cohere, Mistral, xA

## 星数曲线

```mermaid
xychart-beta
    title "d-kavinraja/revora 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1 --> 154
    line [13, 14, 15, 35, 73, 86, 95, 109, 116, 126, 131, 135, 137, 142, 141, 139, 137, 139, 140, 141, 142]
```

2026-11-27 13 → 2026-12-26 142（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `0615df6b4200` · [字段定义](../../DATASET.md)*
