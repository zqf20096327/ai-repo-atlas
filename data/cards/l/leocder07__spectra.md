# leocder07/spectra

⭐ 19 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leocder07/spectra) · [官网](https://pypi.org/project/spectra-ai/) · 个人维护

**8 个 AI agent 给代码仓库六维评分并把关 PR**

以 CLI 和 GitHub Action 形式提供的仓库评分工具：一个 planner agent 划分任务，六个专项 agent 并行分析架构、安全、质量、文档、依赖、性能，critic agent 复核发现项，输出加权 A+ 到 F 评分、HTML/JSON/SARIF 报告，可在 CI 中按阈值阻断 PR。另含无需 API key 的 ai-lint 离线检查器，检测 GitHub workflow 中不可信文本到达 AI agent 的路径。评分需 Anthropic API key，单次运行约 5-10 分钟、花费数美元，支持成本上限、增量缓存与 Ed25519 签名报告。作者声明为 alpha 软件（0.9.x），输出为启发式结果需人工核验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- planner + 六专项 agent + critic 的多 agent 评分流水线，全部运行在 Claude Opus 4.7
- 输出 HTML/JSON/SARIF 报告，CI 中按 --fail-on 与 --min-score 阻断合并
- ai-lint 模式离线检测 workflow 中 AI agent 的提示注入风险，无需 API key
- 支持成本上限（--max-cost-usd）、增量缓存与跨扫描记忆

## 适用场景

- 在 CI 中给 PR 评分并阻断低于阈值的合并
- 采用或发版前对仓库做六维体检
- 免费检查自己的 GitHub workflow 是否有不可信文本流入 AI agent

## 场景标签

`多智能体` `代码审查` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: **8 AI agents grade your repository from A+ to F on six dimensions, and can block a pull request that drops below yo
> L83: A planner agent reads the file tree (never the code) and splits the work. Six specialist agents (architecture, secu
> L91: - **CI gates.** `--fail-on <severity>` and `--min-score <n>` set the exit code, so a pipeline can block a merge.

## 星数曲线

```mermaid
xychart-beta
    title "leocder07/spectra 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-31 19 → 2027-01-01 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `235830695c3a` · [字段定义](../../DATASET.md)*
