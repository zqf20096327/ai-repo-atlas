# fullstackhouse/cerber

⭐ 13 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/fullstackhouse/cerber) · [官网](https://fullstack.house/blog/cerber) · 组织维护

**本地优先的 AI 代码评审驾驶舱：人工把关后再发送 GitHub**

cerber 以 CLI 加本地 Web 驾驶舱的形式运行：调用已登录的 Claude Code 对 GitHub PR 起草评审，产出的 JSON 工件（摘要、分章走读、行内草稿评论、带 0–100 置信度的判定）存于本地 `~/.cerber/`，在浏览器中逐条保留/改写/丢弃，经人工点击 Send 才以用户账号发布。评审过程完全本地且只读；仅支持 GitHub，依赖 Claude Code 付费订阅，无 API key 通路；通知仅限 macOS 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 评审工件为纯 JSON，可 cat、编辑或管道处理
- 默认全部本地只读，仅 Send 按钮/自选自动发送/转交三种人工操作可写入 GitHub
- 草稿评论按 blocker/minor/nit 分级，判定附 0–100 置信度
- 队列轮询 GitHub 待审 PR 并预生成草稿，支持逐行向评审者提问

## 适用场景

- 维护者批量预审收件箱里的 PR 草稿后再发送
- 担心评审机器人擅自发布评论、要求人工把关的团队
- 以自己的账号发布 AI 起草的评审评论

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: **AI code-review cockpit.** Claude reviews your pull requests into local
> L13: **Nothing reaches GitHub until you explicitly say so.** Reviewing is 100% local
> L60: **Claude Code is a hard requirement, and a paid one.** Cerber drafts reviews by

## 星数曲线

```mermaid
xychart-beta
    title "fullstackhouse/cerber 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-11-30 14 → 2026-12-29 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1f7f8eae903f` · [字段定义](../../DATASET.md)*
