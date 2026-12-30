# d-kavinraja/revora

⭐ 142 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/d-kavinraja/revora) · [官网](https://revora-pr.vercel.app/) · 个人维护

**自托管 AI 代码审查平台：全仓库索引后审查 PR**

自托管、自带密钥的 AI 代码审查平台。每次 PR 时克隆仓库，构建全仓库索引（8 类代码图与仓库智能分析），检索与 diff 相关文件并压缩进预算化提示，再调用用户配置的 LLM 产出发现；验证引擎对照代码复核以剔除幻觉、去重并按严重度排序后发布到 GitHub。提供临时/持久 AI 聊天工作台、kLLM 本地推理管理、kLLM Cloud 可选中继池与管理控制台。通过 Docker Compose 或无 Docker 启动器运行，数据默认存本地 SQLite/JSON，支持可选 PostgreSQL。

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

- 每次 PR 构建全仓库索引：8 类代码图与仓库智能分析
- 验证引擎复核 AI 发现，剔除幻觉、去重并按严重度排序
- BYOK 接入 Gemini/OpenAI/Claude/DeepSeek/Ollama 等，经 LiteLLM 路由
- kLLM 本地推理为默认路径，kLLM Cloud 可选且非必需

## 适用场景

- 在自己的服务器上运行 AI 代码审查并保留数据
- 为 PR 生成带仓库上下文且经复核的审查意见
- 用本地推理的模型执行代码审查而不依赖托管配额

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  Self-hosted AI code review that indexes your whole repo before commenting on your PR.
> L30: comments need **repository context**: on every pull request it clones the repo, builds an index
> L66: - **Managed inference**: kLLM for local inference on your own machine (server-owned provider with model readiness/a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `3481a98e9209` · [字段定义](../../DATASET.md)*
