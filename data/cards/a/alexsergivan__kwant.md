# alexsergivan/kwant

⭐ 708 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队应用：多机器人协作执行任务**

以单个 Rust 二进制（内嵌 React Web 应用）交付的自托管多机器人协作系统：机器人通过 @mention 互相移交工作，任务卡片只有在本体验证检查通过后才标记为 Verified；支持按空间隔离机器人与账户、定时例程、风险步骤审批（支付操作始终需确认）、带逐字核验来源链接的事实回答。可搭配用户已有的 Claude/Codex/Grok CLI 登录或 Anthropic/OpenAI/xAI API 密钥运行，提供 macOS/Linux/Windows 桌面应用、服务器二进制与移动端网页入口，许可证为 AGPL-3.0。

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

- 单文件 ~40 MB Rust 二进制，无遥测、无需注册
- Mission board 卡片仅在工具自行执行检查后标记 Verified 并保留凭证
- 多账户引擎管理：用量耗尽自动切换到下一账户
- 风险步骤审批卡（git push、网络调用、支付始终询问）

## 适用场景

- 在本地或服务器上运行一支互相协作的 AI 机器人团队
- 让机器人定时执行巡检、报告类任务并在无人时持续工作
- 需要审批卡管控机器人高风险操作（部署、支付）
- 按工作/家庭等场景分空间管理不同的机器人与账户

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 791
    line [16, 361, 454, 494, 540, 522, 556, 594, 652, 692, 699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708]
```

2026-11-01 16 → 2026-12-06 708（+692）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `cc7ccadd91e7` · [字段定义](../../DATASET.md)*
