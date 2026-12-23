# thenaxon/somora_agent

⭐ 36 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/thenaxon/somora_agent) · [官网](https://somora.ai) · 组织维护

**本地自托管的多 agent 团队服务器：共享记忆、任选模型**

在本机运行的小型服务器，托管用户配置的多个 agent：每个 agent 有独立角色、私有记忆、模型偏好与工具权限，可通过 team.yaml 编排汇报关系并在 agent 间互相委托。核心机制包括：会话队列统一处理消息与定时触发、后台 dream 周期把稳定知识沉淀为共享 Obsidian wiki、五种引擎（Claude/ChatGPT/Grok/Gemini/OpenAI 兼容端点）对话中切换且历史与工具继承。支持聊天与代码构建两类 agent、语音通话、共享浏览器、MCP 外接与定时 Sentinel。需 Node ≥22.22.2 与至少一个 LLM 后端订阅或本地模型服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 团队配置（team.yaml 汇报关系、agent 间委托与子 agent）
- 对话中斜杠命令切换五种引擎，历史与工具跨引擎继承
- 共享长期记忆：dream 周期将稳定知识沉淀为 Obsidian wiki
- MCP 外接、共享 Chromium 浏览器、实时语音与定时 Sentinel 触发

## 适用场景

- 在一台机器上运行个人 agent 团队并共享长期记忆
- 同一对话中在云端订阅模型与本地模型间切换
- 让 builder agent 在指定仓库中长期执行编码任务
- 通过定时或条件触发唤醒 agent 做例行检查

## 场景标签

`多智能体` `Agent 记忆` `编码 Agent` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L78: A small server you run on your machine that hosts your agents. You chat
> L67:  OpenAI-compatible endpoint (Ollama, LM Studio, vLLM, OpenRouter) with a
> L56:  permissions. A `team.yaml` tells every agent who reports to whom. Agents

## 星数曲线

```mermaid
xychart-beta
    title "thenaxon/somora_agent 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-24 35 → 2026-12-23 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ceb68c3041aa` · [字段定义](../../DATASET.md)*
