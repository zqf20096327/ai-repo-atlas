# Kickass-Labs/openpersist

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Kickass-Labs/openpersist) · [官网](https://openpersist.dev) · 组织维护

**面向 agent 开发者的实时视频/语音/文本流基础设施**

openpersist 为实时 agent 提供基础设施：应用通过一条持久连接向开源模型发送视频、音频与文本流，模型以文字或函数调用流式返回。内置屏幕帧保持、turn-taking、断线重连、会话持久化与函数调用去重等机制，兼容 OpenAI Realtime 格式，支持按名称切换 llama.cpp、vLLM、Ollama、LM Studio 运行的开源模型。通过 uv 从 PyPI 安装，要求显卡或 Apple 芯片 Mac，亦可通过 --at 指向远程 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单连接实时传输视频/音频/文本，返回文字与函数调用
- 会话在连接或服务器中断后可恢复，调用不丢失、不重复
- 兼容 OpenAI Realtime 格式，为 OpenAI Realtime API 构建的 agent 改动配置即可接入
- 支持 Gemma、Qwen、Ministral、Nemotron 等模型在 llama.cpp/vLLM/Ollama/LM Studio 运行

## 适用场景

- 让 agent 实时观看屏幕并执行 computer-use 任务
- 用开源模型替代闭源实时 API 搭建语音/视觉 agent
- 构建需要在网络中断后继续执行的长时任务 agent

## 场景标签

`GUI 自动化` `多模态` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open source infrastructure for real-time agents.**
> L21: The ones that run live mostly depend on closed models. To do it with an open one, you first have to build the video
> L26: - **Easy to add.** It speaks OpenAI's Realtime format, so agents that are built for it connect with one command.

## 星数曲线

```mermaid
xychart-beta
    title "Kickass-Labs/openpersist 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-30 9 → 2027-01-01 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `092767ac4fee` · [字段定义](../../DATASET.md)*
