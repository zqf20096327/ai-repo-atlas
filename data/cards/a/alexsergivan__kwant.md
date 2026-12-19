# alexsergivan/kwant

⭐ 724 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队二进制：多人协作、审批与例程**

以单个 Rust 二进制（内嵌 React Web 应用）分发的自托管 AI 机器人团队工具：多 bot 各有角色与模型，通过 @mention 交接工作，Mission 看板将任务转为卡片，仅当 kwant 自身运行检查（如测试）时任务才标记 Verified；支持多个 Space、按计划的 routines、风险步骤审批卡（支付操作始终询问）、带逐字引文校验的网页事实来源、IMAP/GitHub 只读的未完成事项发现。桌面端覆盖 macOS/Linux/Windows(beta)/手机，也可部署到服务器，AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 ~40MB Rust 二进制，内嵌 Web 应用，无遥测无注册
- 任务仅在 kwant 自身运行检查后标记 Verified，附证据回执
- 多账号故障转移：CLI 登录、API key、自建兼容服务器按优先级切换
- 风险步骤审批卡机制，支付命令在任何模式下都需确认

## 适用场景

- 在一台笔记本或服务器上运行自己的多机器人协作团队
- 让 bot 执行自动化任务，关键步骤（如 git push）需人工批准
- 按用途分 Space 管理工作与个人项目及各自的 bot 与账号
- 定时例程：如每日早晨自动检查结账错误并汇报

## 场景标签

`多智能体` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A team of AI bots on your laptop or server. The lead bot hands work to the others, risky steps wait for your OK, an
> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 677 --> 727
    line [682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 723]
```

2026-11-20 682 → 2026-12-19 723（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b194e0597a65` · [字段定义](../../DATASET.md)*
