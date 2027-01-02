# shiwenwen/hope-agent

⭐ 1,879 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/shiwenwen/hope-agent) · 个人维护 · 中文 README

**跨设备桌面 AI 助手，记忆+自主目标，可部署 NAS/云**

本地优先的桌面个人 AI agent，基于 Rust/Tauri/React 构建，可常驻为服务运行于 NAS 或云端。核心机制：Goal 定义结果、Workflow 动态编排多 Agent 执行、Loop 定时/事件驱动推进，配合跨会话记忆、全文与向量检索、技能沉淀。Design Space 从提示或参考图生成 10+ 种产物，Knowledge Space 与 AI 共同编辑 Markdown 并可挂载 Obsidian。工具执行需权限审批，支持 Docker 沙箱与配置回滚；macOS 完整支持，Linux/Windows 为实验性。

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

- Goal/Workflow/Loop 长时任务体系，支持暂停、恢复、预算与保守审计
- 跨会话分层记忆 + 全文/向量检索 + 空闲期整理（Dream Diary）
- Design Space 生成 10+ 种产物，支持版本历史与多格式导出
- 设备间会话交接：Desktop/Server/Web/ACP 共用同一核心

## 适用场景

- 独立开发者在桌面工作区内讨论改动、检查仓库、编辑文件并运行检查
- 整理研究与文档来源，把简报变成可审阅的草稿或设计
- NAS/自托管用户经浏览器或 IM 通道访问常驻实例，运行定时任务
- 桌面发起任务，经 IM 在手机上继续，回桌面审阅结果

## 场景标签

`AI 助手` `多智能体` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A desktop AI assistant that hands off across your devices and gets to know you better the more you use it — also ru
> L36: **Hope Agent** is a local-first, desktop-first personal AI agent that can also run continuously as a service. It op
> L61:  🧭 Completes work, not just replies Goal defines the outcome, Workflow dynamically organizes execution, and Loop de

## 星数曲线

```mermaid
xychart-beta
    title "shiwenwen/hope-agent 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1869 --> 1958
    line [1949, 1950, 1951, 1950, 1898, 1897, 1876, 1877, 1878, 1879, 1879]
```

2026-12-04 1,949 → 2027-01-02 1,879（-70）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d5185ff89f1f` · [字段定义](../../DATASET.md)*
