# alexsergivan/kwant

⭐ 714 · Rust · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队应用：多 bot 协作、审批与例行任务**

kwant 以单个 Rust 二进制（内嵌 React 应用）提供自托管的 AI 机器人团队：每个 bot 有角色、声音与模型，通过 @mention 交接工作，任务只有在 kwant 自身运行检查通过后才标记 Verified。支持 spaces 分区、定时 routines、收件箱、风险步骤审批卡（支付始终询问）、每 bot 规则与账号回退顺序。依赖用户已有的 Claude/ChatGPT/Grok 账号或 Anthropic/OpenAI/xAI API key。提供 Mac/Linux/Windows 安装包、手机端访问与 Docker 自托管。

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

- 单 ~40MB Rust 二进制，内嵌 Web 应用，无遥测、无注册
- 任务 Verified 机制：kwant 亲自运行检查并留存凭证
- 多账号与回退顺序，支持 CLI 登录、API key 及兼容服务器
- 风险步骤审批卡，支付命令在所有模式下均需确认

## 适用场景

- 在本地或服务器运行一支分工明确的 AI bot 团队
- 让 bot 定时执行例行任务并等待我审批高风险步骤
- 为工作、副业与家庭分别建立独立 space 与 bot 组

## 场景标签

`多智能体` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L44: - **A team, not a chat tab.** Each bot has its own role, voice ("soul") and model. Bots @mention each other to hand
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 503 --> 740
    line [540, 522, 556, 594, 652, 692, 699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 714]
```

2026-11-12 540 → 2026-12-11 714（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `9202f25f530d` · [字段定义](../../DATASET.md)*
