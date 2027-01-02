# mergewatch/mergewatch.ai

⭐ 26 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/mergewatch/mergewatch.ai) · [官网](https://mergewatch.ai) · 组织维护

**自托管的 GitHub App：多 AI agent 并行审查每个 Pull Request**

MergeWatch 是一个 GitHub App，收到 PR webhook 后并行运行 6 个专项审查 agent（安全、bug、风格、错误处理、测试覆盖、注释准确性）加 2 个工具 agent（摘要与架构图），由 orchestrator 去重、按严重度排序并给出 1-5 的 merge readiness 评分，评论贴回 PR 并创建 Check Run。支持 Anthropic、LiteLLM、Amazon Bedrock、Ollama 四种 LLM 后端，可经 .mergewatch.yml 按仓库配置模型与 agent，org 管理员可在 dashboard 定义强制性自定义 agent。可通过 Docker Compose 三服务自托管（服务器、Next.js dashboard、PostgreSQL 16），代码不存储；SaaS 与自托管均可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个专项审查 agent 并行运行，orchestrator 去重并给出 1-5 merge 评分
- LLM 后端可插拔：Anthropic / LiteLLM（100+ 供应商）/ Amazon Bedrock / Ollama 本地
- PR 评论交互：@mergewatch review/summary/提问，支持按需重审
- org 级自定义审查 agent，可设 advisory 或 blocking（critical 时 fail check 并请求变更）

## 适用场景

- 给 GitHub 仓库安装后自动审查每个 PR 并在合并框显示通过/失败
- 在自托管、无云账号的环境用本地 Ollama 模型跑代码审查
- 组织管理员跨仓库统一强制执行安全或风格审查规则
- 跳过锁文件/文档类琐碎 PR 以节省调用成本

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: MergeWatch is a GitHub App that reviews every pull request with a team of specialized AI agents running in parallel
> L21: - **Any LLM** — Anthropic, AWS Bedrock, LiteLLM (100+ providers), or Ollama for fully local/air-gapped
> L38: docker compose up -d

## 星数曲线

```mermaid
xychart-beta
    title "mergewatch/mergewatch.ai 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [27, 26, 26]
```

2026-12-04 27 → 2027-01-02 26（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `95bc30b4c623` · [字段定义](../../DATASET.md)*
