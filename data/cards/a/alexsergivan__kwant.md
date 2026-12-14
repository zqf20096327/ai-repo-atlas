# alexsergivan/kwant

⭐ 717 · Rust · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队应用：多机器人协作完成任务**

以单个 Rust 二进制（内嵌 React 网页应用，约 40 MB）形式自托管运行的多机器人团队系统：多个机器人各有角色、语气与模型，通过 @mention 互相交接工作；任务以卡片呈现在 Mission board 上，仅当 kwant 本身运行检查（如测试或文件校验）通过才标记 Verified。支持按空间隔离工作与生活、定时例程、风险步骤审批卡（支付类操作始终询问）、事实引用逐字核验等机制。提供 macOS/Linux/Windows 桌面应用、服务器二进制与 Docker，AGPL-3.0 开源。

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

- 多机器人协作：@mention 交接、消息按匹配度路由给合适机器人
- 任务仅在实际检查通过后标记 Verified，附证据回执
- 风险步骤审批卡（git push、网络调用、支付始终询问）
- 多引擎多账户：CLI 登录、API key、OpenAI/Anthropic 兼容服务器，带优先级与用尽回退

## 适用场景

- 在个人电脑或服务器上运行自己的 AI 机器人团队处理日常工作
- 让多个分工机器人协作完成开发、支持、调研类任务
- 对机器人执行的风险操作与支付命令保留人工审批
- 按工作/项目/生活划分空间，各自配置机器人与账户

## 场景标签

`多智能体` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L44: - **A team, not a chat tab.** Each bot has its own role, voice ("soul") and model. Bots @mention each other to hand
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 582 --> 733
    line [594, 652, 692, 699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715]
```

2026-11-15 594 → 2026-12-14 715（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `821d3b3d8ef9` · [字段定义](../../DATASET.md)*
