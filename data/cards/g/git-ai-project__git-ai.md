# git-ai-project/git-ai

⭐ 3,101 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/git-ai-project/git-ai) · [官网](https://usegitai.com) · 个人维护

**Git 扩展：将仓库中 AI 生成代码逐行归属到 agent、模型与 prompt**

git-ai 是一个开源 Git 扩展，在安装后自动将每行 AI 生成的代码链接到产生它的 agent、模型和 prompt，数据存于 Git Notes。工作方式为编码 agent 调用 git-ai checkpoint 记录归属，提交时写入行级归因数据，并在 rebase、squash、merge、stash 等 Git 重写操作中移动和合并归属。提供 git ai blame（git blame 的替换命令）、git ai stats（聚合 AI 代码占比、采纳率、token 成本）等命令，不使用 Git hooks、不包装 Git 二进制、可离线工作。README 声明不用 AI 或启发式检测 AI 代码，而是由 agent 显式报告。CLI 为 Apache 2.0，另有 teams 版本提供 prompt 存储与跨仓库聚合统计（自托管或云）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行级归属：每行 AI 代码链接到 agent、模型与 prompt，存储于 Git Notes
- 在 rebase/squash/stash/cherry-pick 等 Git 重写操作中保留归属
- git ai stats 输出 AI 代码占比、采纳率、token 用量与成本（JSON）
- 不依赖 Git hooks、不包装 Git 二进制，本地离线运行无需登录

## 适用场景

- 区分提交中人工与 AI 编写的代码并追溯生成 prompt
- 统计团队 AI 代码从生成到合入生产的占比与采纳率
- 在 CI 与代码评审流程中保留 AI 归属信息

## 场景标签

 · 领域:开发者工具/版本控制

## 证据(README 行号)

> L6: Git AI is an open source git extension that tracks the AI-generated code in your repositories. After installing the 
> L137: 1. Coding Agents call `git-ai checkpoint` whenever they write code or modify files with bash scripts.
> L138: 1. On commit, Git AI stores line-level attribution data in Git Notes, linking each line of AI-generated code to th

## 星数曲线

```mermaid
xychart-beta
    title "git-ai-project/git-ai 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3028 --> 3107
    line [3034, 3035, 3039, 3040, 3042, 3047, 3053, 3061, 3062, 3065, 3064, 3068, 3072, 3076, 3077, 3078, 3079, 3084, 3087, 3090, 3091, 3094, 3097, 3099, 3101, 3101]
```

2026-12-04 3,034 → 2027-01-02 3,101（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f2516e9cc480` · [字段定义](../../DATASET.md)*
