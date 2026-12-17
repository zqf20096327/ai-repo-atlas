# d-kavinraja/revora

⭐ 142 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/d-kavinraja/revora) · [官网](https://revora-pr.vercel.app/) · 个人维护

**自托管的整仓库索引 AI 代码审查平台**

Revora 是一个开源、自托管的 AI 代码审查平台：在每次 pull request 时克隆仓库，构建整仓库索引（8 类代码图谱与仓库智能分析），检索与 diff 相关的文件并压缩进预算化提示词，再调用用户配置的 LLM 产出审查意见；发布前由验证引擎对照代码复核发现项，去重并排序。架构为 FastAPI 后端 + Next.js 前端 + PostgreSQL，经 GitHub App 接收 webhook。自带聊天工作区、kLLM 本地推理管理、管理后台。要求 BYO API key，无托管配额。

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

- 每次 PR 构建整仓库索引与 8 类代码图谱，再检索 diff 相关上下文
- 验证引擎在发布前对照代码复核模型发现项
- BYOK 多供应商路由（LiteLLM），key 加密存储且执行上下文不可变
- Docker Compose 自托管，数据存于自有 PostgreSQL

## 适用场景

- 自托管替代托管型审查 bot，保留数据与模型选择权
- 让 PR 审查意见基于仓库全量上下文而非仅 diff
- 团队为不同仓库配置不同供应商与模型路由

## 场景标签

`代码审查` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Self-hosted AI code review that indexes your whole repo before commenting on your PR.
> L30: Most AI review bots see only the diff. Revora is built around the idea that useful review

## 星数曲线

```mermaid
xychart-beta
    title "d-kavinraja/revora 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 155
    line [10, 13, 14, 15, 35, 73, 86, 95, 109, 116, 126, 131, 135, 137, 142]
```

2026-11-20 10 → 2026-12-17 142（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `eefea9cb2d9d` · [字段定义](../../DATASET.md)*
