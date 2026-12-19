# polyglav/polyglav

⭐ 25 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/polyglav/polyglav) · [官网](https://polyglav.com/) · 个人维护

**终端里的多专家协作 AI agent 运行框架**

运行于终端的 AI agent 工具：用户描述目标后，它拆解为步骤、编排多个专家 agent 按顺序执行并传递结果。支持 REPL、CLI、HTTP API 与 MCP 驱动，可读写文件、搜索网页、运行命令、编辑代码并提交，权限按工具与类别控制。纯 Python 标准库实现、零依赖，密钥与会话以本地文本存储，可选择完全本地运行。通过 curl 安装脚本或 pipx 安装，首次运行提供逐项引导配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个任务拆分为多个专家 agent 顺序执行并传递结果
- 支持 REPL、CLI、HTTP API、MCP 多种驱动方式，可 headless 运行
- 零依赖：纯 Python 标准库实现
- 多 provider 支持：Ollama、OpenAI、Groq、Anthropic 或任意 OpenAI 兼容端点

## 适用场景

- 端到端完成代码变更：规划、实现、评审分工协作
- 定时任务自动化：刷新文档、更新 changelog、汇总日志
- 作为工具被其他 agent 通过 HTTP 或 MCP 调用
- 基于本地笔记或论文文件夹生成带来源的摘要

## 场景标签

`AI 助手` `编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Polyglav is an AI agent that lives in your terminal. You describe an outcome once, it breaks the job into steps, br
> L26: - **Zero dependencies** - pure Python standard library. No dependency supply chain to audit, no lockfile churn, and
> L28: - **Many providers, any model** - Ollama, OpenAI, Groq, Anthropic, OpenCode, or any OpenAI-compatible endpoint, pic

## 星数曲线

```mermaid
xychart-beta
    title "polyglav/polyglav 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-19"]
    y-axis "stars" 10 --> 26
    line [11, 15, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-20 11 → 2026-12-19 25（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `34d18f12f60e` · [字段定义](../../DATASET.md)*
