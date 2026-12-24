# kstevica/captain-claw

⭐ 210 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kstevica/captain-claw) · [官网](https://captain-claw.com) · 个人维护

**自托管多 Agent 平台：编排团队、记忆与编码流水线**

Captain 是一个 Python 编写的自托管多 Agent 平台（MIT 许可），提供 Flight Deck 控制台：可生成专家 Agent 团队（132 个内置原型）、七种编排模式、六层共享记忆、Code 编码流水线（计划→构建→独立评审）、Flows 确定性工作流、Taskboard 任务核验与防伪守卫。支持 BotPort 让多台设备上的 Deck 互通 Agent，可通过 Web、WhatsApp、Telegram、M5Stack 语音设备交互，支持匿名化与数据室保护隐私，可接任何主流 LLM 或用 Ollama 100% 本地运行。通过 pip 安装，含公共 Agent 页面、团队 kiosk 等团队功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七种编排模式与 89 个内置工具、6 层共享记忆
- Code 编码流水线：计划→构建→三名独立评审→修复，每阶段 git 提交
- Crew 将 Claude Code、Codex、OpenCode、Crush、Pi 作为执行成员
- 匿名化与数据室机制，模型读取前将敏感信息替换为 token

## 适用场景

- 自托管一套多 Agent 团队来协作完成软件工程任务
- 把面向客户/学员的 Agent 发布为带访问码的公共页面
- 让本地运行（Ollama）的 Agent 处理含敏感信息的工作流

## 场景标签

`多智能体` `Agent 记忆` `工作流自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: > Most AI tools give you one agent in a chat box. Captain **Flight Deck** is a multi-agent command center: spawn sp
> L36: - **🔓 Yours, end to end.** Self-hosted, MIT, bring your own keys or run 100% local with Ollama. No lock-in.

## 星数曲线

```mermaid
xychart-beta
    title "kstevica/captain-claw 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 198 --> 211
    line [199, 200, 201, 202, 203, 204, 208, 209, 210, 210]
```

2026-11-25 199 → 2026-12-24 210（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5785282c4569` · [字段定义](../../DATASET.md)*
