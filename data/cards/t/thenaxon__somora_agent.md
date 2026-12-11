# thenaxon/somora_agent

⭐ 36 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/thenaxon/somora_agent) · [官网](https://somora.ai) · 组织维护

**本地优先的个人 AI agent 团队服务器：共享记忆、任意模型**

一个运行在自己机器上的小型服务器，托管多个可配置的个人 AI agent：每个 agent 有独立人格、私有记忆、模型偏好与工具权限，agent 间可互相委托（team.yaml 定义汇报关系）。聊天 agent 负责对话与编排，builder agent 在仓库中长期构建软件。后台 dream cycle 将稳定知识沉淀为共享 Obsidian wiki。支持在对话中途切换 Claude、ChatGPT、Grok、Gemini 及任何 OpenAI 兼容端点，历史与工具跨引擎延续。提供 Web/TUI/移动客户端，可选技能、浏览器、语音通话、定时触发器等扩展。需 Node ≥22.22.2，Linux 或 macOS。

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

- 多 agent 协作：agent 间委托、子 agent、team.yaml 汇报结构
- 对话中途切换五个引擎（Claude/ChatGPT/Grok/Gemini/OpenAI 兼容端点），工具注册表共用
- 后台 dream cycle 将对话中的事实提升为共享 Obsidian wiki
- 每 agent 可配置的 MCP 服务器工具网关与权限门控

## 适用场景

- 在自己电脑上搭一套可长期记忆的个人 AI 助手团队
- 让 builder agent 在代码仓库中自主规划、编辑、测试并汇报
- 用本地模型（Ollama 等）替代云订阅运行 agent
- 通过定时/条件触发器让 agent 在后台监听并响应事件

## 场景标签

`多智能体` `Agent 框架` `Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L64: - **Any model, one conversation.** Flip between Claude (your Claude
> L78: A small server you run on your machine that hosts your agents. You chat
> L78: A small server you run on your machine that hosts your agents. You chat
> L169: - **At least one LLM backend:** a Claude subscription (engine

## 星数曲线

```mermaid
xychart-beta
    title "thenaxon/somora_agent 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-25", "2026-12-11"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-12 35 → 2026-12-11 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7284f84eb579` · [字段定义](../../DATASET.md)*
