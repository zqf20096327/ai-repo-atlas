# gauravsharmaGG/mergejudge-runner

⭐ 53 · JavaScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/gauravsharmaGG/mergejudge-runner) · [官网](https://mergejudge.si) · 个人维护

**自托管 AI PR 代码审查 GitHub Action，按风险车道做合并门禁**

提供 GitHub Action 与 CLI 两种形态，对拉取请求执行确定性规则检查加可选的两轮对抗式 AI 验证（第一轮提出缺陷候选并引用 diff 行，第二轮独立尝试证伪），将每个 PR 分入 auto/review/block 三条风险车道并输出状态检查。配置从 PR 的 base 分支读取以防 PR 自身削弱门禁；支持规则-only 模式，无需 API key。提供反馈学习机制，将经验记录写入 lessons 分支并按周期生成配置修改提案 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- auto/review/block 三风险车道加 mergejudge/lane 状态检查
- 确定性规则作为最低风险底线，AI 只能上调不能下调
- 两轮对抗式验证：提出候选缺陷后独立证伪
- 规则-only 模式零模型 API 调用，代码不出外部

## 适用场景

- 给团队仓库加带可审计风险策略的 PR 审查门禁
- 用自备模型 key 在自有 runner 上审查 PR diff
- 按受保护路径与密钥检查等规则拦截高风险 PR

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: MergeJudge (`mergejudge-runner`) is a self-hostable, MIT-licensed GitHub Action and CLI that evaluates pull requests
> L7: - **Three risk lanes (`auto`, `review`, `block`):** Sorts every pull request into `auto` (low risk, not a guarantee)
> L12: - **No API key required for rules-only mode:** Run deterministic, rules-only PR gating (`provider: none`, or withou

## 星数曲线

```mermaid
xychart-beta
    title "gauravsharmaGG/mergejudge-runner 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-25", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 28 --> 57
    line [46, 35, 31, 30, 55, 54, 53, 53]
```

2026-11-08 46 → 2026-12-08 53（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8c7f325015fc` · [字段定义](../../DATASET.md)*
