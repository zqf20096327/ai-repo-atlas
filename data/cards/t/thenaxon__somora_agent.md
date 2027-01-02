# thenaxon/somora_agent

⭐ 37 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/thenaxon/somora_agent) · [官网](https://somora.ai) · 组织维护

**本地优先的多 agent 团队框架：共享记忆，任意模型**

在用户自己机器上运行多个个人 AI agent 的框架：每个 agent 有独立角色、私有记忆、模型与工具权限，可互相委托任务；对话中可用斜杠命令在 Claude、ChatGPT、Grok、Gemini 与任意 OpenAI 兼容模型间切换；后台 dream 阶段将持久事实写入 Obsidian vault 的共享 wiki。提供 web、手机、TUI 与 Mac/Windows 客户端，配置、记忆与会话均为 ~/.somora/ 下的纯文件。MIT 许可，处于活跃开发状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 团队：互相委托、每会话单队列分发任务
- 对话中途切换任意 OpenAI 兼容模型，历史与工具保留
- 后台 dream 阶段生成共享长期 wiki（Obsidian vault）
- 支持 MCP 服务器、共享浏览器、语音、SSH 远程机器等工具

## 适用场景

- 在一台自托管机器上运行个人多 agent 团队
- 让 agent 长期积累知识供后续会话复用
- 同一团队同时从浏览器、手机与终端访问

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **Your AI team. Shared memory. Your choice of models.**
> L84: - **A personal agent team.** As many agents as you want, each with its
> L93: - **Any model, one conversation.** Switch between Claude, ChatGPT, Grok,

## 星数曲线

```mermaid
xychart-beta
    title "thenaxon/somora_agent 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-25", "2027-01-02"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-12-04 36 → 2027-01-02 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `03e8630ef9ec` · [字段定义](../../DATASET.md)*
