# alexsergivan/kwant

⭐ 703 · Rust · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队：多机器人协作核验完成任务**

kwant 是一个自托管的开源 AI 机器人团队应用，以单个二进制发布（Rust + Tokio/Axum/SQLite，内嵌 React 前端）。机器人在共享空间中通过 @mention 移交工作、按日程运行例行任务；任务需 kwant 自身运行检查后标记为 Verified。支持每个 bot 的角色规则、多 AI 账户按优先级回退、风险操作审批卡（支付命令始终询问）、Mission 看板、Inbox 收尾事项与 Telegram 审批。面向想在本地/服务器运行自动化机器人团队的个人与团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 bot 空间协作，@mention 移交工作，路由器为每条消息挑选合适 bot
- 任务仅在 kwant 自行运行检查后才标记 Verified，并保留凭证
- 每引擎多账户：CLI 登录、API key 或自建兼容服务器，可设优先级回退
- 审批机制：风险步骤弹审批卡，支付命令在任何模式下都需确认

## 适用场景

- 在本地或服务器上运行一支互相核验的 AI bot 团队处理日常工作
- 通过审批卡控制 git push、网络调用等风险操作的执行
- 按日程自动运行检查、汇总等例行任务并收到失败通知
- 让 bot 只读取账单、表单和 IMAP 邮件，草拟回复但从不自动发送

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L28: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L45: - **"Done" means checked.** The Mission board turns work into cards, one per hand-off. A card turns **Verified** on
> L51: - **Autonomous, with a safety net you control.** Ordinary work runs without stopping. On *Ask only when risky*, the

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 791
    line [16, 361, 454, 494, 540, 522, 556, 594, 652, 692, 699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703]
```

2026-10-30 16 → 2026-12-04 703（+687）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `5d06e1e276aa` · [字段定义](../../DATASET.md)*
