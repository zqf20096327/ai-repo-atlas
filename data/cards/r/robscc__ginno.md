# robscc/ginno

⭐ 19 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/robscc/ginno) · 个人维护 · 中文 README

**本地优先的个人 AI Agent 桌面应用，数据不出本机**

将 AI Agent 所需能力整合为一个桌面应用：多 Agent 对话与编排（中途切换、子 Agent 依赖图、后台工作会话）、提问中继机制、任务面板、工具/权限/技能/MCP/hooks 内置、可视化 Workflow Studio（版本化 DSL 编译为 LangGraph 状态图）、索引 Obsidian 笔记的本地知识库（答案带引用）。无数据库、无账号、无云同步，状态以 JSON/JSONL/Markdown 存于 ~/.ginno/。用户自带模型密钥（OpenAI/Anthropic/DeepSeek 或兼容端点），本应用仅作客户端。目前标注为早期阶段，API 与 UI 仍会变动。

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

- 多 Agent 编排：子 Agent 依赖图、后台工作会话、提问中继（一次性凭据）
- 可视化 Workflow Studio：DSL 编译为 LangGraph 状态图并带实时运行观察
- 本地知识库索引 Obsidian vault，回答附带引用
- 全文件存储，无数据库/账号/云同步，目录可拷贝迁移

## 适用场景

- 在本机运行个人 AI Agent 处理长时任务与目标
- 索引 Obsidian 笔记做带引用的本地问答
- 用可视化工作流搭建可版本化的 Agent 流程

## 场景标签

`Agent 框架` `多智能体` `知识库管理` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A local-first personal AI agent that runs on your own machine.**
> L19: Ginno turns the capabilities an AI agent should have into a **complete desktop app**,

## 星数曲线

```mermaid
xychart-beta
    title "robscc/ginno 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-18", "2026-12-29"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-30 17 → 2026-12-29 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ec7249efd9a9` · [字段定义](../../DATASET.md)*
