# sethyuan/orca-imboss

⭐ 27 · TypeScript · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/sethyuan/orca-imboss) · [官网](https://orca-studio.com/imboss/) · 个人维护 · 中文 README

**聊天窗口里用 AI 员工组建一人公司的桌面应用**

Electron 桌面应用，用户与一个充当幕僚长的 AI Assistant 对话，由它拆解任务、招募带角色/persona 的 AI Employees、开任务群聊并汇报结果。每个员工可配置独立模型、skills、MCP 服务器与定时任务；支持 Anthropic/OpenAI 兼容等多类 API、微信/QQ/Telegram 桥接、本地 HTTP API、远程 Node.js 后端模式（gRPC，单客户端限制）与 GitHub Releases 自动更新。数据存于 ~/.imboss，基于 better-sqlite3 与 Pi SDK。需 Node.js >= 22 与 pnpm 源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Assistant 编排任务：拆解、招募员工、开群聊、分配与汇报
- 员工可配置独立模型、thinking level、skills 与 MCP 服务器
- 桥接微信/QQ/Telegram，可从手机收发任务
- 支持远程后端模式（gRPC + token）与本地 HTTP API 驱动

## 适用场景

- 一个人用多个 AI 员工分工完成研究与写作任务
- 把任务派到微信/Telegram，在手机上跟进进度
- 通过 cron 定时任务让员工自动产出日报或巡检

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: imboss is a desktop app where you chat with an AI **Assistant** who acts as your chief of staff. Tell it what you ne
> L19: 3. **Employees do the work.** Each employee has its own role, persona, model, tools, skills and MCP servers. They r
> L52: - Connect providers through a curated list (Anthropic, OpenAI, DeepSeek, Google, Groq, MiniMax, Moonshot AI, OpenRo

## 星数曲线

```mermaid
xychart-beta
    title "sethyuan/orca-imboss 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-19", "2026-12-25"]
    y-axis "stars" 23 --> 28
    line [24, 25, 27, 27]
```

2026-11-26 24 → 2026-12-25 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fb9ec4583a2d` · [字段定义](../../DATASET.md)*
