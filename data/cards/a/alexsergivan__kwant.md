# alexsergivan/kwant

⭐ 742 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的多 AI bot 团队应用：协作、交接与审批**

以单个 Rust 二进制（内嵌 React 网页应用）提供的自托管 AI bot 团队：多个 bot 各有角色、声音与模型，通过 @mention 互相交接工作，任务只有在本体验证检查通过后才标记 Verified 并保留凭据。支持 spaces 隔离、定时例程、审批卡（支付类命令始终询问）、IMAP/GitHub 只读线索整理、MCP 工具服务器与共享浏览器。面向想在自有设备上运行 AI bot 团队的个人用户。限制：Linux 桌面版与 Windows 版为 beta，部分功能在 Windows 不可用。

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

- 单 ~40 MB Rust 二进制，无遥测、无需注册，AGPL-3.0
- bot @mention 交接与 @fit 路由，任务验证通过才标记 Verified
- 审批机制：git push、网络调用、支付类命令显示审批卡
- 多账户/多引擎配置：Claude/Codex/Grok CLI 登录或 API key，含默认与优先级回退

## 适用场景

- 在个人电脑或 VPS 上自托管一组分工协作的 AI bot
- 为家庭与工作分别建立隔离的 bot 空间与账户
- 夜间定时运行巡检例程并通过 Inbox 查看结果
- 让 bot 写代码但对 push/部署等生产操作保留人工审批

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L45: - **"Done" means checked.** The Mission board turns work into cards, one per hand-off. A card turns **Verified** on
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 695 --> 746
    line [701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735, 741, 742]
```

2026-11-25 701 → 2026-12-24 742（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6791b5502aa9` · [字段定义](../../DATASET.md)*
