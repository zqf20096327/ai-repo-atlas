# andrearaponi/walden

⭐ 63 · Go · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/andrearaponi/walden) · [官网](https://andrearaponi.github.io/walden/) · 个人维护

**给用编码代理开发团队的规格验证 CLI：证明代码符合规格**

一个确定性 Go CLI，将功能从意图推进到认证发布：规格以 EARS 验收标准书写并带稳定 ID，设计须覆盖全部标准，每个叶子任务附可执行验证证明，完成任务记录绑定规格链与代码的证据。文档或代码变更后以 staleness 指纹暴露失效证明，`walden release check` 作为 CI 发布门。多数用法是通过编码代理（Claude Code 等）安装 AI 技能来起草与驱动 CLI，人工审批环节保留给用户；也可不经代理直接使用 CLI 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段门控流程：Requirements→Design→Tasks→Execute，各阶段有审批门
- trace 表格逐条显示规格语句的证明覆盖与 verified/failed 状态
- freshness 指纹：规格或代码变更后暴露不再成立的证明
- AI skill 与 CLI 双产物安装，分别由 Skills CLI 与 GitHub releases 管理

## 适用场景

- 规格驱动的功能开发中保持规格与代码的可追溯一致
- CI 中作为发布门拦截证明失效的特性
- 在既有仓库中评估并采纳已完成的规格证明
- 让编码代理按规格流程起草需求与任务并驱动 CLI 执行

## 场景标签

 · 领域:开发者工具/规格驱动开发

## 证据(README 行号)

> L8: Walden proves that your code meets its spec, and shows what is no longer proven when either one changes. It is an op
> L31: Most teams run Walden through a coding agent. The AI skill handles the non-deterministic half — asking clarifying q
> L173: Prefer to drive the CLI directly? The Quickstart walks one real feature from `walden repo init` to a releasable ve

## 星数曲线

```mermaid
xychart-beta
    title "andrearaponi/walden 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-27", "2026-11-30"]
    y-axis "stars" 41 --> 65
    line [43, 44, 52, 54, 43, 58, 59, 60, 61, 62, 63, 63]
```

2026-10-28 43 → 2026-11-30 63（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9cffbe19451b` · [字段定义](../../DATASET.md)*
