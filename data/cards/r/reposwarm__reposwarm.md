# reposwarm/reposwarm

⭐ 325 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/reposwarm/reposwarm) · 组织维护

**为 AI 编码代理生成多仓库架构文档的 CLI 平台**

RepoSwarm 对多个代码仓库进行分析，生成标准化的 .arch.md 架构文件，并提交到共享的 hub 仓库供编码代理作为上下文读取，同一输出也可用于新人 onboarding 与架构评审。支持 GitHub、GitLab、CodeCommit、Azure DevOps 和 Bitbucket 五种 Git 提供方，模型后端支持 Anthropic API、Amazon Bedrock 或 LiteLLM 代理。基于 Temporal 工作流运行，提供增量更新检查、DynamoDB/文件缓存、按仓库类型的专用提示词，并设有凭据文件不发送清单。运行依赖 Docker 与 Git，生成结果需人工审核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成标准化 .arch.md 并集中提交到 hub 仓库供代理读取
- 支持 Anthropic API、Amazon Bedrock、LiteLLM 三种模型后端
- 按 commit/branch/提示词版本判定增量重分析，DynamoDB 或文件缓存
- 内置凭据文件过滤清单，按固定顺序选取文件保证同 commit 提示一致

## 适用场景

- 把多仓库架构文档作为 AI 编码代理的工作区上下文
- 新成员 onboarding 时快速了解整个代码库组合的架构
- 定期对全部仓库做并行架构分析与评审

## 场景标签

 · 领域:开发者工具/文档自动化

## 证据(README 行号)

> L3: RepoSwarm analyzes repositories and generates standardized `.arch.md` architecture files.
> L4: It commits the results to a shared hub repository that coding agents can read as context.
> L11: - **Model backends:** Anthropic API, Amazon Bedrock or a LiteLLM proxy.

## 星数曲线

```mermaid
xychart-beta
    title "reposwarm/reposwarm 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-25"]
    y-axis "stars" 320 --> 326
    line [322, 321, 322, 323, 324, 325, 325]
```

2026-11-26 322 → 2026-12-25 325（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b50890c97d31` · [字段定义](../../DATASET.md)*
