# medhiclb/HelixAI

⭐ 41 · TypeScript · AGPL-3.0 · 推送 2026-11-22 · [GitHub](https://github.com/medhiclb/HelixAI) · [官网](https://helix-agence.fr) · 个人维护 · 中文 README

**本地优先的开源 AI 桌面工作台：聊天、Agent、代码、RAG 与微调**

面向需要数据留在本地的团队与组织的开源桌面应用（AGPL-3.0，macOS/Windows/Linux），集成聊天、Agent、编码代理、知识库（RAG）与模型微调。默认通过 LM Studio 引擎在本地机器运行模型并按内存自动选型；接入云模型需自行填入 API key。提供审批门控的连接器（邮件、日历、Slack、MCP 等）、定时任务、会议转录、团队账号与审计日志、白标配置，并暴露 OpenAI 兼容 API 与 helix 命令行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：通过 LM Studio 引擎按机器内存自动选择并安装开源模型
- 知识库 RAG：本地索引文档，回答附引用，按权限隔离可见文档
- Helix Code 编码代理（基于 OpenCode），支持 VS Code 扩展与 helix CLI
- 从问答示例微调小模型（Apple Silicon 用 MLX，NVIDIA 用 Unsloth）

## 适用场景

- 在组织内部署自有 AI 工作台，文档与对话不出本机
- 为团队建共享知识库，问答带出处引用
- 用公司问答示例微调专属小模型并在聊天中使用
- 通过审批门控的连接器让 Agent 处理邮件、日历等任务

## 场景标签

 · 领域:AI 工作台/本地 LLM 应用

## 证据(README 行号)

> L6:  Chat, agents, coding, knowledge bases and fine-tuning in one open-source desktop app,
> L41: - **Local by default.** Models run on your machine or on your organisation's server, through
> L139: - **Knowledge bases (RAG)**: gather documents, the instance indexes them on the machine, and

## 星数曲线

```mermaid
xychart-beta
    title "medhiclb/HelixAI 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-01"]
    y-axis "stars" 22 --> 42
    line [26, 28, 30, 23, 36, 37, 36, 37, 39, 38, 39, 40, 41, 41]
```

2026-10-29 26 → 2026-12-01 41（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1a41e297cbf3` · [字段定义](../../DATASET.md)*
