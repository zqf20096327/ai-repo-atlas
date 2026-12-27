# alexsergivan/kwant

⭐ 746 · Rust · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队：分工协作、审批与定时任务**

以单个 Rust 二进制（内嵌 React 网页）交付的自托管应用：多个 AI 机器人组成团队，共享聊天、@mention 交接任务、按日程运行 routine；Mission board 把工作变成卡片，只有 kwant 检查、队友评审或用户确认后才标记 Verified；风险步骤弹审批卡，支付类命令始终要求确认；按空间隔离 bots、账号与规则。支持 macOS/Linux/Windows 桌面应用、服务器二进制或 Docker、手机主屏访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器人 @mention 交接与按消息自动选 bot 的路由机制
- 任务仅经检查/评审/人工确认后标记 Verified 并保留证据收据
- 多引擎多账号配默认与优先级，额度用尽自动切换
- 风险步骤审批卡，支付命令在所有模式下必确认

## 适用场景

- 在个人服务器上运行自己的多机器人协作团队
- 让机器人定时执行巡检/汇总类例行任务
- 让机器人写代码但 push/deploy 等操作先经人工审批
- 按工作/个人项目划分独立空间隔离机器人与账号

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L44: - **A team, not a chat tab.** Each bot has its own role, voice ("soul") and model. Bots @mention each other to hand
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 695 --> 750
    line [721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735, 741, 742, 744, 745, 746]
```

2026-11-28 721 → 2026-12-27 746（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `abe5403ac320` · [字段定义](../../DATASET.md)*
