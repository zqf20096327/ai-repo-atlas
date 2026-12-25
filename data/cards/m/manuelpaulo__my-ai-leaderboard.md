# manuelpaulo/my-ai-leaderboard

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/manuelpaulo/my-ai-leaderboard) · [官网](https://airankingaggregator.com) · 个人维护

**把自测的 AI 模型结果变成盲评排行榜并发布为静态网站**

一个 CLI 工具与 GitHub 模板：将用户对 AI 模型的测试产物（图片、视频、游戏链接、社交帖子）整理为带 SHA-256 哈希的 attempts，经人工盲评两两投票后，用 Bradley-Terry 加 bootstrap 区间计算排名，构建为静态网站部署到 GitHub Pages 等托管平台。数据以开放的 ranking/0.1 格式存于用户自己的仓库。提供浏览器内的新手路径（无需本地安装），本地路径需要 Node.js 20+。每条排名附带 AGENTS.md 供 AI 编码代理使用，judge 命令强制人类投票。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 盲评两两比较机制：无模型名、随机侧别、约 10% 对子交换侧别校验
- Bradley-Terry 评分加 95% bootstrap 区间，按区间下端排序
- 失败结果计入排名（判为输给所有有效尝试）并声明选择策略
- 输出开放格式 ranking/0.1，可被第三方聚合器读取

## 适用场景

- 我想对比新旧两个模型版本并发布一条 battle 页面
- 团队在选型前把各模型的测试结果整理成可核查的排行榜
- 评测爱好者把自己的 vibe test 从社交帖变成结构化数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L68: Push it to a GitHub repository, set **Settings → Pages → Source: GitHub Actions** once, and every push publishes it
> L121: ## How the ranking is computed
> L134: - **No number without uncertainty.** Strength is a Bradley-Terry estimate (ties count half, weak prior), shown as 

## 星数曲线

```mermaid
xychart-beta
    title "manuelpaulo/my-ai-leaderboard 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e264b393b176` · [字段定义](../../DATASET.md)*
