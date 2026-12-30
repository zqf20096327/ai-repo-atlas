# shiwenwen/hope-agent

⭐ 1,878 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/shiwenwen/hope-agent) · 个人维护 · 中文 README

**面向个人用户的跨端桌面 AI 助手，支持记忆与自主目标推进**

本地优先、桌面优先的个人 AI agent，以 Rust/Tauri/React 构建，可常驻 NAS 或云端服务化运行。核心机制包括 Goal/Workflow/Loop 组成的长任务推进体系、跨会话持久记忆（全文与向量检索、离线沉淀）、Design Space 与 Knowledge Space、MCP 工具调用、多 Agent 编排，以及跨桌面/浏览器/IM 通道的会话交接。工具执行需权限与审批，支持 Docker 沙箱；macOS 提供完整体验，Linux/Windows 为实验性支持。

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

- Goal/Workflow/Loop 机制支持目标持续分解执行，可暂停恢复
- 跨会话持久记忆与 Fast/Deep Recall，空闲期离线沉淀
- 一击式本地模型接入：自动完成 Ollama 安装与模型下载
- 桌面/服务器/Web/ACP 共享同一核心，会话可跨设备与 IM 交接

## 适用场景

- 在桌面与手机间通过 IM 通道续接同一任务会话
- 让助手在无人值守时持续推进带完成标准的目标
- 组织研究资料并从 brief 生成可审阅的草稿或设计
- 自托管一个常驻 NAS/云端的个人实例

## 场景标签

`AI 助手` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L36: **Hope Agent** is a local-first, desktop-first personal AI agent that can also run continuously as a service. It op
> L65:  🌐 Handoff across devices, always available Desktop / Server / Web / ACP share the same core. The same session, mem
> L118:  🦙 One-click local models No account, API key, or terminal required. Pick a model that fits your hardware and Hope

## 星数曲线

```mermaid
xychart-beta
    title "shiwenwen/hope-agent 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-30"]
    y-axis "stars" 1869 --> 1958
    line [1945, 1946, 1949, 1950, 1951, 1950, 1898, 1897, 1876, 1877, 1878, 1878]
```

2026-12-01 1,945 → 2026-12-30 1,878（-67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7339d6d10640` · [字段定义](../../DATASET.md)*
