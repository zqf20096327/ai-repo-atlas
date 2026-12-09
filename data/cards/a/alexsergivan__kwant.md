# alexsergivan/kwant

⭐ 710 · Rust · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的多 AI 机器人团队：协作、交接与审批**

单二进制自托管应用（Rust + 内嵌 React），提供共享聊天空间中互相 @mention 交接任务的机器人团队；任务在 Mission 板上以卡片呈现，只有 kwant 自身运行检查通过才标记 Verified；支持按空间隔离机器人/账号，多种 AI 账号按优先级回退，风险步骤与支付操作弹出审批卡。支持定时 routines、收件箱与遗留事项发现、MCP 工具服务器与共享浏览器。提供 macOS/Linux/Windows 桌面应用、安装脚本、Docker 及源码构建。AGPL-3.0 许可，无遥测。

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

- 机器人团队 @mention 交接工作，Mission 板验收需 kwant 自行运行检查
- 每个引擎多账号与优先级回退：CLI 登录、API key 或自建兼容服务器
- 风险步骤审批卡与支付强制确认，Flight School 渐进放权
- 单 ~40 MB 二进制含 web 应用，无遥测，支持 spaces 隔离与定时 routines

## 适用场景

- 在自己的服务器上自托管一组协作 AI 机器人处理日常任务
- 让机器人在受控审批下运行命令和浏览器操作
- 按工作/家庭等场景分开管理机器人、账号与定时任务

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A team of AI bots on your laptop or server. The lead bot hands work to the others, risky steps wait for your OK, an
> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 26 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 428 --> 747
    line [454, 494, 540, 522, 556, 594, 652, 692, 699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 710]
```

2026-11-10 454 → 2026-12-09 710（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `ac16639b251b` · [字段定义](../../DATASET.md)*
