# rnr1721/depthnet

⭐ 44 · PHP · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rnr1721/depthnet) · 个人维护

**自托管 AI Agent 平台：记忆、工具、调度与消息渠道一体化**

基于 Laravel 的自托管 Agent 平台，将记忆（笔记、情景日志、语义向量记忆、世界模型图）、工具（Docker 沙箱代码执行、tmux 终端、Playwright 浏览器、MCP 服务器）、调度（cron 式自主唤醒）与消息渠道（Telegram、语音、REST API）整合为单一系统，通过 Web UI 配置。每个 preset 即一个 agent，按「组装上下文→调用模型→执行工具→存储结果」循环运行，支持多 agent 协作与编排。无 Supervisor 无法自主思考，沙箱代码执行依赖 Docker 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化记忆：语义向量记忆、情景日志、人物别名与世界模型图
- 隔离 Docker 沙箱代码执行（PHP/Python/Node.js/shell）与持久 Playwright 浏览器
- 自主唤醒调度（单次/间隔/每日/cron）与多 agent 编排流水线
- 本地 Whisper+Piper 语音容器，数据不出主机

## 适用场景

- 在 Telegram 搭建能记住历史对话的个人助理
- 给编码/研究 agent 配独立沙箱跨多轮执行长任务
- 接入 Home Assistant 构建读取传感器和摄像头的家庭 agent
- 研究长时运行的自主 agent 的目标与身份演化

## 场景标签

`Agent 记忆` `多智能体` `AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A self-hosted platform for persistent AI agents — memory, tools, schedules and messengers built as one system.** |
> L91: - A **preset** is an agent: a model, a system prompt, and a set of enabled plugins and capabilities.
> L92: - Each preset runs its own **cycle**: assemble context (history, memory, RAG) → call the model → execute the tools 

## 星数曲线

```mermaid
xychart-beta
    title "rnr1721/depthnet 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-14 44 → 2026-12-25 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5c8aeba5baa7` · [字段定义](../../DATASET.md)*
