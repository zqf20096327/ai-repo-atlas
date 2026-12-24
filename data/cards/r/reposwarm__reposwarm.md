# reposwarm/reposwarm

⭐ 325 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/reposwarm/reposwarm) · 组织维护

**为 AI 编码 agent 跨仓库生成架构文档的工具**

RepoSwarm 分析多个代码仓库，用 Claude 生成标准化的 .arch.md 架构文件，并提交到集中的结果仓库供 agent 作为上下文读取，同一输出可用于新人入职与架构评审。流水线为：健康检查→克隆→按仓库类型加载提示词→缓存检查→结构分析→AI 分析→写入 arch 文件→推送 hub。增量更新依据提交、分支与提示词版本判断，结果缓存于 DynamoDB 或本地文件；运行基于 Temporal 工作流，本地需 Docker 运行。生成结果需人工复核。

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

- 生成标准化 .arch.md 架构文件并汇总到结果 hub 仓库
- 支持 GitHub、GitLab、CodeCommit、Azure DevOps、Bitbucket 五种 Git 平台
- 按提交/分支/提示词版本做增量更新，DynamoDB 或文件缓存
- 发送给模型的文件有固定顺序与字符预算，并排除凭据与密钥文件

## 适用场景

- 把架构文档集中供编码 agent 跨仓库查阅
- 团队新成员入职时了解多仓库架构
- 定期对仓库组合做架构评审
- 并行调查组织内所有仓库并检索架构文档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: RepoSwarm analyzes repositories and generates standardized `.arch.md` architecture files.
> L117: **Pipeline:** Health check → Clone → Load prompts (for the repo's given type, else `generic`) → Cache check (stops
> L96: - 🔍 **AI-Powered Analysis** — Uses Claude to deeply understand codebases

## 星数曲线

```mermaid
xychart-beta
    title "reposwarm/reposwarm 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-24"]
    y-axis "stars" 320 --> 326
    line [321, 322, 321, 322, 323, 324, 325, 325]
```

2026-11-25 321 → 2026-12-24 325（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e8598b2433fd` · [字段定义](../../DATASET.md)*
