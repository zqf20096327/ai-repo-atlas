# moelsaka01/tierview

⭐ 3 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/moelsaka01/tierview) · 个人维护

**按风险分层路由 Claude 代码审查的 CLI，附成本回执**

读取 git diff，用确定性规则（auth、SQL、并发、边界变更等）为每个 hunk 打风险分，路由到能处理它的最便宜 Claude 模型；模型不确定、自相矛盾或报告严重问题时升级到更高层级复核，高层级可否决低层级结论。结束后输出按层级统计 token 与成本的回执，并附全用最贵模型的对比估算。支持订阅路径（复用 Claude Code CLI）与 API key 后端，提供 GitHub Action 审查 PR。README 明确基准样本量小、结果不显著，且 GitHub Action 未在真实环境验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性规则给每个 hunk 风险评分并分层路由模型
- 基于置信度、自相矛盾与严重度的跨层升级复核
- 输出按层级的 token/成本回执与全贵模型对比
- --dry-run 零模型调用预览路由与成本估算

## 适用场景

- 用已有 Claude 订阅对本地 diff 做分层代码审查
- 在 GitHub PR 上自动审查并控制单次成本上限
- 先 dry-run 查看风险评分与预估再决定是否真实审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: tierview reads a diff, scores each hunk for risk with deterministic rules (auth, SQL, memory, concurrency, boundary
> L33: ### Free path: your Claude subscription, no API key
> L44: Or install it: `npm install -g tierview`. Needs Node 22 or newer.

## 星数曲线

```mermaid
xychart-beta
    title "moelsaka01/tierview 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4879b9a52c69` · [字段定义](../../DATASET.md)*
