# Anil-matcha/suparagent

⭐ 7,402 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Anil-matcha/suparagent) · [官网](https://suparagent.ai) · 个人维护

**自托管 AI 同事工作区：命名 agent、记忆、例程与审批**

为 AI 同事提供统一工作区的开源应用：创建带名称、角色、引擎、工作区与审批设置的 agent，支持团队委派（lead 委派给专家）、记忆保存与召回、定时/webhook 例程、任务板与日历、MCP 工具市场与 Composio 应用连接，动作可设为 Ask-first 等审批模式。本身不含模型，需接入 Claude Code、Codex、Gemini CLI、OpenRouter 或 OpenAI 兼容 API 等引擎。桌面端从源码运行或下载实验性安装包，亦可自托管服务器；托管服务为独立产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 命名 agent 支持 job、workspace、记忆、例程与审批模式
- 团队委派：lead agent 拆分任务交给专家并汇总
- 接入多种引擎：Claude Code、Codex、Gemini CLI、OpenRouter、Ollama 等
- 例程按计划/webhook/手动运行，动作需人工审批

## 适用场景

- 为不同岗位创建多个 AI 同事并分配工作区协作完成任务
- 定时执行提示词例程并逐次审查结果
- 通过 Composio/MCP 给 agent 接入 GitHub、Gmail 等工具
- 自托管服务器上保持 agent 与例程持续可用

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L140: Connect an engine you already use: Claude Code or Codex CLI, Gemini CLI,
> L143: as Ollama or LM Studio. Available tools vary by engine; image input and agent
> L153: When an agent answers, the selected engine receives the prompt and the context

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/suparagent 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7135 --> 7426
    line [7159, 7171, 7173, 7184, 7204, 7215, 7231, 7244, 7256, 7262, 7267, 7270, 7275, 7288, 7294, 7298, 7304, 7313, 7325, 7333, 7356, 7362, 7368, 7382, 7389, 7399, 7402]
```

2026-11-25 7,159 → 2026-12-24 7,402（+243）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `efe472539337` · [字段定义](../../DATASET.md)*
