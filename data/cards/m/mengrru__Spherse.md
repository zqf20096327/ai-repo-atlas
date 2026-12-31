# mengrru/Spherse

⭐ 110 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mengrru/Spherse) · [官网](https://spherse.mengru.work) · 个人维护 · 中文 README

**本地运行的个人 Agent 运行时：多 Agent 共享数据空间并组装应用**

Spherse 是一个本地运行的 Agent 运行时基础设施：以本地文件夹为共享数据空间，支持多个拥有独立提示词、工具权限、Skill、MCP Server 与 Session 的 Agent 协作；Trigger 提供 Cron 定时与事件驱动的自动化；内置 HTTP Preview Server 托管 HTML 页面，页面可经 UI SDK 读写数据、创建会话与触发 Agent，形成完整 Workspace。桌面应用提供 macOS/Windows/Linux 安装包，安装后需配置一个 LLM Provider API Key 方可创建空间和 Agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 共享同一本地数据空间，各自拥有独立配置与 Session
- Trigger 自动化：Cron 定时与自定义事件驱动，保存执行状态与日志
- HTML + UI SDK 把 Agent 与数据组合成交互应用，Workspace 整体可分发
- 本地优先：数据以普通文件保存，路径权限约束与危险操作需用户批准

## 适用场景

- 多个角色持续维护世界观与互动叙事舞台
- 带仪表盘、日报和自动整理流程的个人记录系统
- 研究、摘要和归档 Agent 协作的知识工作台
- 移动端通过 Web 客户端连接桌面运行时

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: **一个本地运行、开箱即用的个人 Agent 运行时。**
> L15: Spherse 是一套让用户运行 Agent、管理本地数据并消费自制内容的基础设施。

## 星数曲线

```mermaid
xychart-beta
    title "mengrru/Spherse 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-23", "2026-12-28", "2026-12-31"]
    y-axis "stars" 102 --> 111
    line [103, 104, 105, 106, 108, 109, 110, 110]
```

2026-12-01 103 → 2026-12-31 110（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ccd827da4958` · [字段定义](../../DATASET.md)*
