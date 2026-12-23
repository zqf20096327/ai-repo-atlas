# rokbenko/roboglot

⭐ 304 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/rokbenko/roboglot) · [官网](https://pypi.org/project/roboglot/) · 个人维护

**用自然语言指挥机器人并以 LLM 为其大脑的通信层**

面向机器人拥有者的通信与控制层：终端或 Claude 里用自然语言下达目标，LLM 逐次调用机器人自身的技能（verbs）直至完成，并受许可技能、步数、人工确认等契约约束。支持单机器人与团队模式（各机器人持 LLM 分工协作）、从未谋面的机器人以签名护照互验后通信。8 种机器人适配器中仅 SO-101 机械臂在真实硬件上运行过，其余 7 个仅在内存 mock 后端上运行，另有若干仅从厂商图纸描述而未驱动。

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

- LLM 逐次选择机器人 verbs 的 agent 控制循环，带允许清单、步数与人工确认门控
- Team 模式：多个机器人各持 LLM，互相通告能力并分工
- Robot Passport：未谋面的机器人互验所有者签名护照后才通信
- 云 API 与本地 LLM（Ollama/vLLM/llama.cpp/LM Studio）均可作大脑；提供 MCP server 供 Claude 接入

## 适用场景

- 用一句话指挥 SO-101 机械臂执行 waved 类目标动作
- 通过 Claude 的 MCP 对话直接操控机器人 mock 或真实机械臂
- 给机器人团队下达一个目标让它们分工（文档注明跨机协作尚未实现）
- 无硬件时用 uvx 加 mock 后端在 60 秒内体验 agent 循环

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Roboglot is the communication layer between people and robots, and between robots themselves.
> L57: - **Bring any LLM.** Claude, OpenAI, Gemini, Grok, Mistral, DeepSeek, Cohere, Qwen, Kimi, GLM and Meta work over th
> L58: - **Know every robot by its name.** Each kind of robot joins through an adapter, which declares what the body is an

## 星数曲线

```mermaid
xychart-beta
    title "rokbenko/roboglot 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 300 --> 307
    line [301, 302, 305, 306, 305, 304, 304]
```

2026-12-04 301 → 2026-12-23 304（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `76e9ca014948` · [字段定义](../../DATASET.md)*
