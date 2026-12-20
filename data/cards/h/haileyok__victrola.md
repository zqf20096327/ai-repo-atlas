# haileyok/victrola

⭐ 29 · Python · MIT · 推送 2026-11-15 · [GitHub](https://github.com/haileyok/victrola) · 个人维护

**单操作者的个人 AI agent 运行时，支持 Discord 与网页对话**

Victrola 是一个通用型个人 AI agent 框架：操作者通过本地 Web 界面或 Discord 与其对话，agent 具有持久记忆、调度器，并可用 TypeScript 编写自己的工具，在沙箱化 Deno 进程中运行（限定文件系统范围、无网络、256 MB V8 堆、60 秒超时）。工具调用通过单一 execute_code 原语实现批量链式调用。内置记忆（FTS5+向量混合检索、RAG 召回）、定时任务与条件触发器、Bluesky/AT Protocol 操作、Web 搜索等工具；自建工具需操作者审批后方可启用。模型侧支持 Anthropic、OpenAI 及 OpenAPI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 可在 Deno 沙箱中用 TypeScript 编写自有工具，需操作者审批
- 条目式记忆系统：FTS5 关键词+本地 Ollama 向量余弦相似度混合检索
- 定时任务与条件触发器：条件脚本先运行再决定是否唤醒 agent
- 单一 execute_code 原语实现多工具调用链，减少往返次数

## 适用场景

- 通过 Discord 或网页与个人 agent 对话执行任务
- 为 agent 设置定时/条件触发的自动化任务并事后审计
- 让 agent 读写 Bluesky/AT Protocol 账户的通知与记录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: A general-purpose personal AI agent harness. You chat with it through a local web interface or through Discord. It w
> L10: Victrola is a single-operator agent runtime. You (the operator) drive it through chat. The agent has persistent mem
> L12: Victrola supports Anthropic, OpenAI, or any OpenAPI compatible endpoint like Ollama or llama-cpp.

## 星数曲线

```mermaid
xychart-beta
    title "haileyok/victrola 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-21 29 → 2026-12-20 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `870af418a290` · [字段定义](../../DATASET.md)*
