# d-kavinraja/revora

⭐ 142 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/d-kavinraja/revora) · [官网](https://revora-pr.vercel.app/) · 个人维护

**自托管的仓库级上下文 AI 代码审查平台**

自托管、自带 API key 的 AI 代码审查平台：每次 PR 时克隆仓库，构建含 8 类代码图的全仓库索引，检索与 diff 相关的文件并按 token 预算压缩后调用用户配置的 LLM；验证引擎在发布前逐条复核发现，去重、排序并过滤幻觉。通过 LiteLLM 路由接入多家提供商，支持 Docker Compose 或无 Docker 启动器两种运行方式，默认本地 SQLite 存储，另含临时/持久聊天工作台与 kLLM 本地推理及管理控制台。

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

- 每次 PR 构建全仓库索引（8 类代码图）后做上下文检索与分阶段压缩
- 验证引擎复核模型发现，过滤幻觉、去重并按严重度排序
- BYOK 多提供商接入（Gemini/OpenAI/Claude/DeepSeek/Ollama 等）经 LiteLLM 路由
- Docker Compose 与无 Docker 启动器两种自托管路径，默认本地 SQLite 存储

## 适用场景

- 对 GitHub 仓库的 PR 做带仓库上下文的自动审查
- 在内网私有化部署代码审查并自持数据与 API key
- 本地 checkout 模式下无需 GitHub App 即可审查代码

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L29: Most AI review bots see only the diff. Revora is built around the idea that useful review
> L32: diff-relevant files, compresses them into a budgeted prompt, and only then calls the LLM.
> L66: - **Managed inference**: kLLM for local inference on your own machine (server-owned provider with model readiness/a

## 星数曲线

```mermaid
xychart-beta
    title "d-kavinraja/revora 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 3 --> 154
    line [15, 35, 73, 86, 95, 109, 116, 126, 131, 135, 137, 142, 141, 139, 137, 139, 140, 141, 142, 141, 142, 142]
```

2026-12-03 15 → 2027-01-01 142（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `48cb85df6394` · [字段定义](../../DATASET.md)*
