# reposwarm/reposwarm

⭐ 325 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/reposwarm/reposwarm) · 组织维护

**为 AI 编码代理生成多仓库架构文档的工具**

RepoSwarm 通过 Temporal 工作流对多个 Git 仓库执行分析流水线（缓存检查→克隆→类型检测→结构分析→提示词选择→AI 分析→存储），生成标准化 .arch.md 架构文件并提交到中心 hub 仓库，供编码代理作为上下文读取；同一输出也可用于新人入职和架构评审。支持 GitHub、GitLab、CodeCommit、Azure DevOps、Bitbucket 五种 Git 托管，模型后端可选 Anthropic API、Amazon Bedrock 或 LiteLLM 代理，按 commits、分支和提示词版本决定增量重分析，结果缓存于 DynamoDB 或本地文件。内置凭据文件过滤、密钥掩码与 token 成本说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成标准化 .arch.md 并提交到供代理读取的中心 hub 仓库
- 支持 GitHub/GitLab/CodeCommit/Azure DevOps/Bitbucket 五种 Git 托管
- 模型后端可选 Anthropic API、Amazon Bedrock 或 LiteLLM 代理
- 凭据文件过滤、密钥掩码与逐文件字符预算机制

## 适用场景

- 为编码代理 workspace 注入跨仓库架构上下文
- 新成员入职时快速了解多仓库代码库结构
- 定期做架构评审并按 commits/分支增量更新文档

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: RepoSwarm analyzes repositories and generates standardized `.arch.md` architecture files.
> L4: It commits the results to a shared hub repository that coding agents can read as context.
> L89: RepoSwarm automatically analyzes your entire codebase portfolio and generates standardized architecture documentati

## 星数曲线

```mermaid
xychart-beta
    title "reposwarm/reposwarm 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-09", "2026-12-12", "2026-12-17"]
    y-axis "stars" 318 --> 326
    line [319, 321, 322, 321, 322, 323, 324, 325]
```

2026-11-18 319 → 2026-12-17 325（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `70ca5290cab7` · [字段定义](../../DATASET.md)*
