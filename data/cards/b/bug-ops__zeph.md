# bug-ops/zeph

⭐ 75 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/bug-ops/zeph) · [官网](https://bug-ops.github.io/zeph/) · 组织维护

**记忆优先的长期运行 AI agent，单二进制支持本地/云运行**

Zeph 是一个以记忆为核心的 AI agent，面向跨会话长期任务用户：分层记忆栈（工作上下文、情景、语义、类型化知识图谱）记录决策原因，SQLite 持久化历史，会话摘要与压缩探针校验。单个约 12 MB Rust 二进制，无 Python/Node/数据库依赖，官方提供 curl 脚本安装；可经 CLI/TUI、Telegram/Discord/Slack 机器人、ACP 接入编辑器、MCP 工具使用。技能为 SKILL.md 文件并支持失败后自动改写，含加密密钥库、沙箱与提示注入检测。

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

- 分层记忆栈：SQLite 历史、语义召回、类型化知识图谱、多跳召回
- 八种 provider 类型开箱即用：Ollama/Claude/OpenAI/Gemini/OpenAI 兼容端点/Candle/Gonka/Cocoon
- 五种路由策略（EMA、Thompson Sampling、Cascade 等）与自动回退
- SKILL.md 技能热加载，失败检测后自动生成改进版本并回滚

## 适用场景

- 跨多天会话的代码工作，记住决策原因
- 团队聊天中部署 Telegram/Discord/Slack 机器人助手
- 完全离线运行 Ollama 本地模型，数据不出机器
- 长时研究循环、文档 RAG、定时任务与多步计划

## 场景标签

`多智能体` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  **A memory-first AI agent for long-running work — local, cloud, or decentralized.**
> L55: |Provider freedom|Ollama, Claude, OpenAI, Gemini, Candle, any OpenAI-compatible endpoint, plus decentralized networ

## 星数曲线

```mermaid
xychart-beta
    title "bug-ops/zeph 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-21", "2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 69 --> 76
    line [70, 71, 72, 73, 74, 75, 75]
```

2026-12-04 70 → 2027-01-02 75（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c4cf90600666` · [字段定义](../../DATASET.md)*
