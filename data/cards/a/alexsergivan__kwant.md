# alexsergivan/kwant

⭐ 741 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队应用：多机器人协作与任务验证**

以单个 Rust 二进制（内嵌 React 应用，约 40 MB）自托管的机器人团队工具：机器人按角色分工、@mention 交接任务，Mission board 以卡片管理工作，任务仅在 kwant 本身运行检查（如测试、文件校验）后才标记 Verified。支持多空间隔离、计划例程、风险步骤审批卡（支付类始终询问）、网页事实逐字核验来源引文。可搭配已有的 Claude/Codex/Grok CLI 或 API key 账号，账号按优先级故障转移。提供 macOS/Linux/Windows 桌面应用与服务器部署。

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

- 单 Rust 二进制自托管，无遥测、无需注册（AGPL-3.0）
- 任务仅在 kwant 自行运行检查后才标记 Verified 并保留凭证
- 多账号按优先级排序，用量耗尽自动切换到下一个
- 风险步骤与支付命令的审批卡机制，支持分空间/分机器人策略

## 适用场景

- 在本地或服务器搭建自己的多机器人协作团队
- 让机器人按计划执行日常任务并汇总到收件箱
- 需要审批卡管控 git push、网络调用等风险操作

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L44: - **A team, not a chat tab.** Each bot has its own role, voice ("soul") and model. Bots @mention each other to hand

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 686 --> 746
    line [691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735, 741]
```

2026-11-24 691 → 2026-12-23 741（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `adb2fe8efa99` · [字段定义](../../DATASET.md)*
