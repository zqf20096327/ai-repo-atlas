# Pro-GenAI/Agent-RT

⭐ 14 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Pro-GenAI/Agent-RT) · [官网](https://agent-rt.pro-genai.com) · 组织维护

**AI agent 轻量运行时：给 agent 提供工具执行与安全边界**

面向 Python 与 TypeScript 的 AI agent 运行时，为 agent 的工具调用、流式输出、结构化输出、权限审批、内存、检查点、沙箱、可观测性与部署提供统一执行边界，无需重量级编排框架。内置 Guard 动作拦截器，可在注入的工具调用运行前阻止；Checkpoints 保留已用预算恢复运行；提供一条 import 迁移路径（兼容 OpenAI/Anthropic/LangChain 等子集）并附带 65+ 仓库迁移测试。通过 PyPI、npm 与 Docker Hub 预构建镜像分发。性能数据来自确定性本地 mock 模型，不含模型延迟与任务质量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Guard 在工具调用运行前拦截有害动作（含注入 shell 命令演示）
- 预算保留式 Checkpoints：按已用 turn/工具/token 预算恢复运行
- 改一行 import 即可从 OpenAI/Anthropic/LangChain 等迁移，迁移前自动跑测试
- Provider-neutral：支持 OpenAI、Anthropic、兼容端点与自定义 provider

## 适用场景

- 为 agent 的工具调用加上权限、审批与沙箱边界
- 把现有基于 LangChain/OpenAI SDK 的 agent 迁移到轻量运行时
- 用检查点机制恢复中断的 agent 运行

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: Agent RT — AI agent runtime
> L5: Agent RT gives agents a clear execution boundary for **tools, streaming, structured output, permissions, approvals, 
> L7: > **One runtime. Two languages. Any model provider. Production controls built in.** 🧩
> L108: - 🔌 **Provider-neutral, two languages** — OpenAI, Anthropic, compatible endpoints, or custom providers, with align

## 星数曲线

```mermaid
xychart-beta
    title "Pro-GenAI/Agent-RT 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2027-01-01"]
    y-axis "stars" 13 --> 22
    line [21, 18, 17, 15, 14, 14]
```

2026-12-03 21 → 2027-01-01 14（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `674a99cc6b82` · [字段定义](../../DATASET.md)*
