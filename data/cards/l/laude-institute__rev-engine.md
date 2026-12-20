# laude-institute/rev-engine

⭐ 37 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/laude-institute/rev-engine) · 组织维护

**以 GitHub Action 形式运行的 AI 代码审查工具**

RevEngine 是可作为 GitHub Action 部署到自己仓库的代码审查工具：在 PR 上评论 /review 触发审查，产出逐行评论与带合并建议的总结，另提供 /review agent（面向管理 PR 的 agent 的输出格式）与 /review recheck（只复查新增提交）两种模式。审查流程分 Review、Verify、Rank 三步：模型以只读工具理解变更，二次校验发现是否成立，再合并重复并按严重性与置信度排序。安全机制包括只读不执行代码、规则文件从 base 分支读取、写权限触发限制。每次审查消耗模型 token 费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- /review、/review agent、/review recheck 三种审查模式
- Review→Verify→Rank 三步审查流水线
- 模型只读代码、不执行代码，PR 文本按不可信输入处理
- 提供 ReviewBench 基准与本地运行方式

## 适用场景

- 在自己仓库里对 PR 自动做 AI 代码审查
- 让管理 PR 的 agent 消费结构化的审查发现
- 修复后只复查新增提交以清除审查结论
- 在不运行代码的前提下约束审查模型的行为

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: **RevEngine** is a code reviewer you can run as a GitHub Action in your own repo.
> L16: 3. The findings come back as one review, with comments on the changed lines and a short summary that opens with mer
> L26: 1. **Review.** A strong model reads the change with read-only tools. It is asked to understand the system before ju

## 星数曲线

```mermaid
xychart-beta
    title "laude-institute/rev-engine 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 28 --> 38
    line [29, 31, 30, 31, 32, 33, 34, 36, 37, 37]
```

2026-11-21 29 → 2026-12-20 37（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8ef6fc819aa0` · [字段定义](../../DATASET.md)*
