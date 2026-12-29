# shiwenwen/hope-agent

⭐ 1,878 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/shiwenwen/hope-agent) · 个人维护

**面向个人用户的跨端桌面 AI 智能体，支持记忆、目标与多 Agent 编排**

本地优先的桌面个人 AI 智能体，基于 Rust/Tauri/React 构建，也可无头部署为 NAS 或云端常驻服务。核心机制包括：Goal 定义结果、Workflow 动态编排多 Agent 执行、Loop 按时间或事件续跑；跨会话记忆分 Global/Project/Agent 三级并支持全文与向量检索；Design Space 从提示生成网站、原型、演示文稿等产物；Knowledge Space 与 AI 共同读写 Markdown 笔记。工具执行走权限与审批流，支持 Docker 沙箱与配置回滚。macOS 提供完整体验，Linux 与 Windows 为实验性支持。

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

- Goal/Workflow/Loop 组合支持目标持续推进与暂停恢复
- 跨会话记忆与 Knowledge Space 共写 Markdown 第二大脑
- Desktop/Server/Web/ACP 共享同一核心，会话可跨设备与 IM 交接
- 内置 MCP 客户端、20+ 生命周期 Hooks 与一键本地模型接入

## 适用场景

- 在桌面工作区里讨论改动、检查仓库、编辑文件并运行检查
- 整理研究资料并把任务简报转成可审阅的草稿
- NAS 上常驻一个实例，通过浏览器或 IM 随时续接任务
- 从想法生成网站、原型或演示文稿并导出交付

## 场景标签

`多智能体` `AI 助手` `聊天机器人` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L36: **Hope Agent** is a local-first, desktop-first personal AI agent that can also run continuously as a service. It op
> L61:  🧭 Completes work, not just replies Goal defines the outcome, Workflow dynamically organizes execution, and Loop de
> L118:  🦙 One-click local models No account, API key, or terminal required. Pick a model that fits your hardware and Hope

## 星数曲线

```mermaid
xychart-beta
    title "shiwenwen/hope-agent 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-29"]
    y-axis "stars" 1869 --> 1958
    line [1945, 1946, 1949, 1950, 1951, 1950, 1898, 1897, 1876, 1877, 1878, 1878]
```

2026-11-30 1,945 → 2026-12-29 1,878（-67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `060c82c97fdd` · [字段定义](../../DATASET.md)*
