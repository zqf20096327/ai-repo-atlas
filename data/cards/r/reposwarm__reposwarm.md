# reposwarm/reposwarm

⭐ 325 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/reposwarm/reposwarm) · 组织维护

**为 AI 编码 agent 生成多仓库架构文档的 CLI 平台**

面向多仓库代码库的架构发现工具：对注册的仓库执行克隆、结构分析、依赖分析与 AI 分析，生成标准化的 .arch.md 架构文档并提交到中央 hub 仓库，供编码 agent 作为上下文读取；架构师与开发者也可将其用于新人入职与架构评审。支持 GitHub/GitLab/CodeCommit/Azure DevOps/Bitbucket 五种 Git 源，模型后端可选 Anthropic API、Amazon Bedrock 或 LiteLLM 代理。基于 Temporal 工作流运行，本地需 Docker 与 Git；按提交、分支与 prompt 版本做增量更新，用 DynamoDB 或本地文件缓存结果。README 说明生成结果需人工复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成标准化 .arch.md 并提交到共享 hub 仓库供 agent 读取
- 五种 Git 提供商与三种模型后端（Anthropic API/Bedrock/LiteLLM）
- 按提交、分支与 prompt 版本判定增量重分析，DynamoDB 或文件缓存
- prompt 中排除凭据/密钥/数据文件等敏感内容（L203-208 列出排除规则）

## 适用场景

- 为跨多仓库工作的编码 agent 提供统一架构上下文
- 新成员入职时快速了解多个仓库的架构
- 定期对代码库组合做架构评审与文档更新

## 场景标签

 · 领域:开发者工具/架构文档生成

## 证据(README 行号)

> L3: RepoSwarm analyzes repositories and generates standardized `.arch.md` architecture files.
> L90: RepoSwarm automatically analyzes your entire codebase portfolio and generates standardized architecture documentati
> L117: **Pipeline:** Health check → Clone → Load prompts (for the repo's given type, else `generic`) → Cache check (stops

## 星数曲线

```mermaid
xychart-beta
    title "reposwarm/reposwarm 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-19"]
    y-axis "stars" 320 --> 326
    line [321, 322, 321, 322, 323, 324, 325, 325]
```

2026-11-20 321 → 2026-12-19 325（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5fc18c6c9606` · [字段定义](../../DATASET.md)*
