# alexsergivan/kwant

⭐ 718 · Rust · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI bot 团队单二进制：多账号、任务交接与审批**

单 Rust 二进制内嵌 React Web 应用的自托管 AI bot 团队系统：机器人通过 @mention 交接工作，Mission board 以卡片跟踪任务，只有 kwant 自己运行检查（测试/文件校验）通过才标记 Verified；支持多个 Space 隔离、定时 routines、审批卡（支付始终询问）、IMAP/GitHub 只读未完成事项发现。通过用户已有的 Claude/Codex/Grok CLI 登录或 Anthropic/OpenAI/xAI API key 运行。提供 macOS/Linux/Windows 桌面应用与服务器部署，AGPL-3.0 开源。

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

- Mission board：kwant 自身运行检查通过才标记 Verified 并保留凭证
- 风险步骤审批卡，支付类操作在任何模式下都询问
- 每引擎多账号、优先级回退与用量耗尽自动切换
- Spaces 隔离 + 定时 routines + Inbox 汇总待办

## 适用场景

- 在自有服务器或笔记本上运行一组分工协作的 AI bot
- 用已有 Claude/ChatGPT/Grok 账号接入而无需单独注册
- 让 bot 定时执行例行任务并保留验证凭证

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A team of AI bots on your laptop or server. The lead bot hands work to the others, risky steps wait for your OK, an
> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 646 --> 727
    line [652, 692, 699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718]
```

2026-11-17 652 → 2026-12-16 718（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `682769fe4393` · [字段定义](../../DATASET.md)*
