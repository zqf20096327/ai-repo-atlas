# WingedGuardian/GENesis-AGI

⭐ 107 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/WingedGuardian/GENesis-AGI) · [官网](https://discord.com/invite/Zkc3XMQpJX) · 个人维护

**可自托管的个人自主 agent 认知架构，基于 Claude Code**

以 Claude Code 为推理引擎的认知架构：围绕它提供持久记忆（SQLite 全文检索、Qdrant 向量、FalkorDB 图谱三层存储融合）、每五分钟运行的调度器、双 ego 自主循环、按动作类别 earned autonomy 与闭环学习（结果分类、程序抽取、Laplace 平滑置信度）。内置 150+ MCP 工具与自建软件工厂流程。通过 host-setup.sh 安装到 Incus 容器，要求 Ubuntu 24.04+、8GB 内存、15GB 磁盘与常驻联网，需 Claude 账号与至少一个 LLM provider key。作者自述单工程师开发，声明非真正 AGI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四层记忆基于 SQLite/Qdrant/FalkorDB 三存储融合召回
- 自主认知循环：调度器五分钟读取信号，双 ego 主动提出工作
- 按动作类别的 earned autonomy，可信记录可展示且可一键撤销
- 开箱提供 150+ MCP 工具：浏览器自动化、研究、内容创作、基础设施监控

## 适用场景

- 部署一个跨会话保留记忆的个人 agent，处理研究、邮件、浏览器任务
- 让 agent 在会话间自主思考、监控并汇报重要事项
- 基于隔离 worktree 与审阅门的 agent 自建软件流程实验

## 场景标签

`浏览器自动化` `编码 Agent` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Run your own personal AGI.** Genesis is an open cognitive architecture you clone, run as your own instance, and e
> L35: - A new kind of model. Reasoning runs on Claude Code and routed LLM providers. Genesis is the orchestration around 
> L68: - **A massive capability layer.** 150+ MCP tools out of the box: browser automation, an outreach pipeline, research

## 星数曲线

```mermaid
xychart-beta
    title "WingedGuardian/GENesis-AGI 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-12", "2026-12-22", "2026-12-24"]
    y-axis "stars" 102 --> 108
    line [103, 105, 106, 107, 107]
```

2026-11-25 103 → 2026-12-24 107（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b531d6f45667` · [字段定义](../../DATASET.md)*
