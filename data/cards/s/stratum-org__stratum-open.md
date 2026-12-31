# stratum-org/stratum-open

⭐ 16 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/stratum-org/stratum-open) · [官网](https://stratum-open.readthedocs.io/en/latest/) · 组织维护

**为开源维护者提供 PR 审查与分诊，可自托管小模型运行**

面向开源维护者的 PR 审查与分诊工具：先读取 PR 并对队列排序，提供无需模型的基础检查（泄露密钥、危险 workflow 变更、不存在的包名）、模型逐行评审与可提交修复建议，以及四档分诊标签。模型在用户自控硬件或 GitHub 免费 runner 上运行，不发送数据到 Stratum；评审规则存放在用户仓库内的 policy.yml。默认走 GitHub Action 流程，也可命令行、GitHub App 或 GitLab（实验性）运行。README 自述状态为早期，AGPL-3.0 许可，贡献需签 CLA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无需模型的基础检查：泄露密钥、危险 workflow 变更、虚构包名检测
- 模型评审输出逐行评论与可提交的修复建议
- 四档分诊标签（ready/needs work/low effort/needs a maintainer）与 PR 队列
- 在 GitHub 免费 runner 上运行 gpt-oss:20b，无需自建服务器或 API key

## 适用场景

- 开源仓库 PR 数量多、难以逐一阅读时排序分诊
- 在不把代码发往第三方服务的前提下获得自动化 PR 评审
- 回放仓库最近 50 个已关闭 PR，查看工具会给出的标签
- 在 CI 中拦截疑似泄露的 API key 与危险 workflow 改动

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: Maintainers now get pull requests faster than they can read them, many of them generated. Stratum Open reads each P
> L23: - **A review by a model** says what the PR does and comments on the lines it thinks are wrong, with a fix you can c
> L45: It runs `gpt-oss:20b` on GitHub's runner, so there's no server to keep. The runner has no GPU, so a review takes mi

## 星数曲线

```mermaid
xychart-beta
    title "stratum-org/stratum-open 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 8 --> 17
    line [9, 10, 12, 11, 12, 14, 15, 16, 16]
```

2026-12-02 9 → 2026-12-31 16（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `98863577a1fd` · [字段定义](../../DATASET.md)*
