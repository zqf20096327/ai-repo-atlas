# primerhq/primer

⭐ 16 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/primerhq/primer) · [官网](https://primerhq.github.io) · 组织维护

**自托管的 AI agent 作业系统：长时任务按日程与事件持续运行**

以 Docker 镜像分发的自托管平台，供用户在其自有机器上长期运行 AI agent 会话：会话可在真实工作区中暂停与恢复，由定时、延迟、webhook 和频道触发器启动，也可等待人或事件后继续。用户通过 Web 控制台用自然语言下达任务，agent 自行构建所需的会话、触发器与工作图。内置 Collections（wiki、runbook、git 版控集合）与语义搜索供 agent 读写，控制台与画布提供人工问答与审批环节。模型后端可自选多种提供商与订阅登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话可暂停/恢复，支持定时、webhook、频道等触发器
- 支持 Anthropic、OpenAI 兼容、Gemini、Ollama、OpenRouter 等后端及订阅登录
- Collections 知识库（wiki、runbook、git 版控）与语义搜索供 agent 读写
- 人工介入机制：问答、审批与 Stop waiting

## 适用场景

- 设定每日 GitHub 摘要等定时任务，agent 自动持续执行
- 夜间研究报告：研究员与评审两个 agent 协作产出经审核的报告
- 在自有服务器上长期运行需要等待人工审批的自动化工作流

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: The self-hosted operating system for AI agents.
> L36: **Work that outlives a chat.** Sessions park and resume, scheduled, delayed, webhook and channel triggers start the
> L40: **Any model, kept in its lane.** Providers for Anthropic, OpenAI-compatible, Gemini, Ollama, OpenRouter and subscri

## 星数曲线

```mermaid
xychart-beta
    title "primerhq/primer 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0126617ec8b9` · [字段定义](../../DATASET.md)*
