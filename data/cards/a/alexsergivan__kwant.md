# alexsergivan/kwant

⭐ 704 · Rust · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管单二进制的多 AI bot 协作团队应用**

以单个 Rust 二进制（内嵌 React Web 应用）提供的自托管 bot 团队运行环境：多个 bot 通过 @mention 交接任务，Mission 看板以卡片追踪，任务仅在 kwant 自身运行检查后标记 Verified。支持按空间隔离 bot、账号与审批规则，多引擎账号按优先级回退，定时例程与收件箱跟踪待办。接入方式为已有的 Claude/Codex/Grok CLI 登录或 Anthropic/OpenAI/xAI API key。付款命令始终弹审批。提供 Mac/Linux/Windows（beta）桌面应用与服务器部署，许可为 AGPL-3.0。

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

- 单 ~40 MB Rust 二进制内嵌 Web 应用，无遥测、无注册
- bot 间 @mention 交接，任务需 kwant 自跑检查才标记 Verified
- 每引擎多账号与优先级回退（Claude/Codex/Grok CLI、Anthropic/OpenAI/xAI key）
- 风险步骤审批卡与付款命令强制审批

## 适用场景

- 在一台笔记本或服务器上自托管一个多 bot 协作团队
- 给定时任务配置 bot 例程（如每天早上检查错误日志）
- 让 bot 写代码但推送 main、部署等生产步骤先人工审批

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `9dcc56b70f62` · [字段定义](../../DATASET.md)*
