# Berchez/SteamReveal

⭐ 31 · TypeScript · 推送 2026-12-30 · [GitHub](https://github.com/Berchez/SteamReveal) · [官网](https://steam-reveal.vercel.app) · 个人维护

**Steam 玩家 OSINT 工具：推断位置、好友网络与 CS 作弊概率**

基于 Next.js 和 TypeScript 构建的 OSINT 工具，面向 Steam 社区用户。输入 Steam URL/ID 后抓取好友与公开资料，通过互友密度做地理三角定位，按互连权重映射前 20 个 Close Friends 社交图。对 CS 玩家调用 Flask 机器学习后端，综合评论情感、好友封禁接近度、账号投入与游戏数据估计作弊概率，并用 FACEIT/GamersClub 封禁调整。支持 CS2 大厅批量扫描、可分享判定卡片、Steam OpenID 登录的追踪告警及 8 种语言界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 互友密度地理三角定位与加权社交图分析（前 20 Close Friends）
- 机器学习模型综合评论情感、封禁历史与游戏数据估算 CS 作弊概率
- CS2 控制台 status 输出批量解析，最多 10 个账号并排比对
- Steam OpenID 登录后可追踪谁查看了自己的资料及后续封禁告警

## 适用场景

- 查询陌生 Steam 玩家的可能所在地区
- 分析自己的好友网络找出联系最紧密的好友
- CS 对局中批量比对多个玩家的封禁状态与作弊概率
- 查看自己被谁搜索并跟踪被分析账号的后续封禁

## 场景标签

`网络安全` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: Counter-Strike (CS) players, it also offers a specialized **Cheater Probability** analysis.
> L25: - **AI Cheater Probability (CS Exclusive):** Calculates the likelihood of a user being a cheater using a machine le
> L50: 4. **AI Prediction (for CS):** A set of features (ban history, comment sentiment, account age/value) is sent to a m

## 星数曲线

```mermaid
xychart-beta
    title "Berchez/SteamReveal 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-31"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-01 30 → 2026-12-31 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `83fa57e3a137` · [字段定义](../../DATASET.md)*
