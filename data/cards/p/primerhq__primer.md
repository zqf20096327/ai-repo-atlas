# primerhq/primer

⭐ 16 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/primerhq/primer) · [官网](https://primerhq.github.io) · 组织维护

**自托管 AI Agent 操作系统：长时程定时与事件驱动任务**

自托管的 Agent 运行平台：Agent 以会话形式在真实工作区中长期运行，支持定时、延迟、webhook 与频道触发，会话可挂起恢复并等待人或事件，持续数小时至数天。内置 primer agent，可用自然语言创建会话与触发器；支持多 agent 协作（如研究员与批评者互相审阅）；提供知识库集合、wiki、runbook 与语义搜索，以及人工问答与审批环节。通过 Docker 部署，首次注册用户成为管理员，设置向导创建模型配置。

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

- 会话可挂起/恢复，支持 scheduled、webhook、channel 等多种触发方式
- 支持 Anthropic、OpenAI-compatible、Gemini、Ollama、OpenRouter 及订阅登录等模型接入
- 知识集合、wiki、runbook 与语义搜索供 Agent 读写
- 人工在环：问答、审批与 Stop waiting

## 适用场景

- 设置每日 GitHub 摘要等定时自动化任务
- 多 agent 辩论生成经过审阅的研究报告
- 在自己机器上长期托管自动化 agent 工作流

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: The self-hosted operating system for AI agents.
> L40: **Any model, kept in its lane.** Providers for Anthropic, OpenAI-compatible, Gemini, Ollama, OpenRouter and subscri

## 星数曲线

```mermaid
xychart-beta
    title "primerhq/primer 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-28 16 → 2026-12-27 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `261bcbdf2fbb` · [字段定义](../../DATASET.md)*
