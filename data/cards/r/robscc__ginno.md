# robscc/ginno

⭐ 19 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/robscc/ginno) · 个人维护 · 中文 README

**本地优先的个人 AI Agent 桌面应用，数据不出本机**

将多 Agent 聊天与编排、工具/权限/技能/MCP/hooks、可视化 Workflow Studio（DSL 编译为 LangGraph 状态图）、本地知识库（索引 Obsidian vault 并带引用回答）、后台任务与长程目标等能力打包为一个桌面应用。无数据库、无账号、无云同步，全部状态以 JSON/Markdown 文件存于 ~/.ginno。技术栈为 Tauri 2 + Next.js + Python/FastAPI。macOS 提供 .dmg 下载，或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 Agent 编排：会话中切换 Agent、子 Agent 依赖图、后台 worker 会话
- 可视化 Workflow Studio，DSL 编译为 LangGraph 状态图并带实时运行观察器
- 全文件存储（无 DB/账号/云同步），文件夹可复制迁移、可 git 管理
- 本地知识库索引 Obsidian vault，回答附带引用出处

## 适用场景

- 在本地桌面一站式使用带工具与权限管理的 AI Agent
- 对自己的 Obsidian 笔记库进行带引用的检索问答
- 编排可视化工作流并委托后台 Agent 执行长任务
- 希望 API key 与数据完全留在本机的场景

## 场景标签

`AI 助手` `多智能体` `工作流自动化` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A local-first personal AI agent that runs on your own machine.**
> L30: - 🔀 **Visual Workflow Studio** — a versioned DSL you compile into a LangGraph state graph, with a live run observer

## 星数曲线

```mermaid
xychart-beta
    title "robscc/ginno 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-18", "2026-12-24"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-25 15 → 2026-12-24 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b0efe96acffa` · [字段定义](../../DATASET.md)*
