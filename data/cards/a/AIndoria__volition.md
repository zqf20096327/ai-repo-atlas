# AIndoria/volition

⭐ 69 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/AIndoria/volition) · 个人维护

**自托管多智能体系统：持久自治 Agent 管理你的 homelab**

自托管的基于 LLM 的多智能体系统，在隔离的 Proxmox LXC 容器中运行持久、可自我克隆的自治代理（Abes）。每个 Abe 拥有三层可追溯长期记忆（日志→摘要→RAG）、通过 Redis 通信、可在人类定义的控制边界内推理、执行操作并派生子代理。架构含 GPU Worker（嵌入/摘要）、Ear（社交感知）、Logger（审计）、Heartbeat（存活监控）与 Dashboard。README 明确声明非即插即用，需 Proxmox VE 主机，且要求授予 SSH+sudo 访问权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久化代理：三层记忆（日志/摘要/RAG）与跨会话恢复
- 代理可在权限内自我派生后代并协同分工（steward 机制）
- Redis 事件总线 + 审计日志 + 心跳监控的架构
- Genesis 流程强制人类声明控制边界与 SSH 范围

## 适用场景

- 让自治代理持续监控和运维家庭实验室的服务器/虚拟机
- 在自设权限边界内尝试多代理协作与自我复制实验
- 搭建带审计与告警的个人代理基础设施

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: Volition (fondly referred to me as the Abiverse) is a self-hosted, multi-agent system designed to run persistent, se
> L65: ## Requirements
> L74:  * As of 8.0 (Public 0.8) guppi.py uses either Openrouter or any OpenAI compatible endpoing (eg llama.cpp/ollama et

## 星数曲线

```mermaid
xychart-beta
    title "AIndoria/volition 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-25", "2026-12-26"]
    y-axis "stars" 68 --> 72
    line [71, 70, 69, 69]
```

2026-11-27 71 → 2026-12-26 69（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d6b14fcf8620` · [字段定义](../../DATASET.md)*
