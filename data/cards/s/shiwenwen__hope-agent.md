# shiwenwen/hope-agent

⭐ 1,878 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/shiwenwen/hope-agent) · 个人维护 · 中文 README

**跨设备桌面 AI 助手：记忆、目标推进、多 Agent 编排，可常驻 NAS/云端**

本地优先的桌面个人 AI Agent，也可作为服务常驻 NAS 或云端。提供原生 GUI（Rust/Tauri/React 构建），核心机制包括：Goal 定义目标并持续分解执行、Workflow 动态编排多 Agent 与工具、Loop 按定时或事件推进、跨会话持久记忆与向量检索、Knowledge Space 以 Markdown 共写作为第二大脑、Design Space 生成网页/原型/演示等交付物。支持授予权限后控制桌面与浏览器、执行命令、调用 MCP 工具，并可经 Telegram/Discord/Slack/飞书等 IM 通道跨设备交接会话。macOS 提供完整体验，Linux/Windows 为实验性支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Goal/Workflow/Loop/Task 组合的长期自主任务推进机制
- 跨会话持久记忆，按 Global/Project/Agent 作用域组织，全文+向量检索
- Design Space 从提示或参考图生成网页/原型/演示等 10+ 交付物并导出代码
- 内置 MCP 客户端与 Hooks，可经 IM 通道跨设备会话交接

## 适用场景

- 在桌面端启动任务，经 IM 在手机上继续，回桌面查看产出
- 让 Agent 持续推进带完成标准的长期目标，可暂停/恢复/调整
- 把分散资料组织进知识空间，跨会话召回上下文并产出草稿
- NAS/自托管用户部署一个常驻实例，经浏览器或 IM 访问

## 场景标签

`多智能体` `AI 助手` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L36: **Hope Agent** is a local-first, desktop-first personal AI agent that can also run continuously as a service. It op
> L61:  🧭 Completes work, not just replies Goal defines the outcome, Workflow dynamically organizes execution, and Loop de
> L118:  🦙 One-click local models No account, API key, or terminal required. Pick a model that fits your hardware and Hope

## 星数曲线

```mermaid
xychart-beta
    title "shiwenwen/hope-agent 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 1869 --> 1958
    line [1894, 1921, 1930, 1941, 1945, 1946, 1949, 1950, 1951, 1950, 1898, 1897, 1876, 1877, 1878]
```

2026-11-25 1,894 → 2026-12-24 1,878（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `70fda04f4379` · [字段定义](../../DATASET.md)*
