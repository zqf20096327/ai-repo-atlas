# alexsergivan/kwant

⭐ 704 · Rust · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队服务：多机器人协作与任务核验**

以单个 Rust 二进制（内嵌 React 网页）分发的自托管机器人团队应用：机器人通过 @mention 交接工作，任务以卡片形式呈现在 Mission board，仅当本体验证通过才标记 Verified；支持多个空间、定时例程、审批卡（支付操作始终需确认）、带来源核验的事实引用、IMAP/GitHub 只读松散事项发现。可运行于 Mac/Linux/Windows 桌面应用或服务器，接入已有的 Claude、Codex、Grok CLI 账号或 API key。AGPL-3.0 许可，无遥测。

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

- 单 ~40MB Rust 二进制，Web 应用内嵌，支持桌面与服务器部署
- Mission board：仅当本体验证通过才标记 Verified，并保留证据收据
- 多账号管理：多引擎账号、默认与优先级、用量耗尽自动切换
- 风险步骤审批卡机制，支付操作在所有模式下均需确认

## 适用场景

- 在自有服务器或笔记本上运行一组协作 AI 机器人
- 为高风险操作（如 git push、支付）设置审批控制
- 按工作/个人/家庭分空间管理不同的机器人与账号
- 定时例程与收件箱跟进未完成事项

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A team of AI bots on your laptop or server. The lead bot hands work to the others, risky steps wait for your OK, an
> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 25 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 791
    line [16, 361, 454, 494, 540, 522, 556, 594, 652, 692, 699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704]
```

2026-10-31 16 → 2026-12-05 704（+688）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `cd4bde7b5602` · [字段定义](../../DATASET.md)*
