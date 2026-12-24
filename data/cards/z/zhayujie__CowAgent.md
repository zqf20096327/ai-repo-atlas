# zhayujie/CowAgent

⭐ 48,492 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zhayujie/CowAgent) · [官网](https://cowagent.ai) · 个人维护 · 中文 README

**开源个人 AI 助手与 Agent Harness：任务规划、工具执行、记忆自进化**

本地部署的个人 AI 代理框架：通过消息渠道接入后由 Agent Core 规划任务并循环调用工具，支持三层长期记忆（含夜间 Deep Dream 蒸馏）、自动整理的本地知识库与知识图谱、Self-Evolution 机制从对话中改进技能。可组建多 Agent 团队并接入 Claude Code、Codex 等外部 Agent；内置 10+ 工具并原生集成 MCP。提供源码一键安装、桌面客户端、移动端与云托管四种使用方式，Web 控制台统一管理模型与渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 22,157 位贡献者
- 涨星:近 1 天 **+13**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- 任务分解与工具循环执行，支持后台运行、定时任务与关键步骤审批
- 三层记忆架构 + Deep Dream 蒸馏 + 关键词/向量混合检索
- 原生 MCP 集成，Skill Hub/GitHub 一键装技能，对话中创建技能
- 多渠道并行：Web、微信、飞书、钉钉、Telegram、Slack 等 12+ 渠道

## 适用场景

- 在我自己的电脑/服务器上 24/7 跑一个私人 AI 助手
- 让多个 Agent 各司其职协作完成复杂任务
- 把 AI 助手接入微信或飞书随时对话
- 自动整理对话沉淀为知识库和知识图谱

## 场景标签

`AI 助手` `Agent 记忆` `知识图谱` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: **CowAgent** is your own open-source AI agent. It runs on your computer, phone and server, plans and completes task
> L53: CowAgent is a complete **Agent Harness**: messages flow in through **Channels**; the **Agent Core** plans and reaso
> L123: CowAgent supports all mainstream LLM providers. **Chat, vision, image generation, ASR/TTS, and embeddings** can ea

## 星数曲线

```mermaid
xychart-beta
    title "zhayujie/CowAgent 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 48010 --> 48517
    line [48052, 48075, 48091, 48116, 48124, 48136, 48152, 48175, 48201, 48225, 48241, 48258, 48273, 48294, 48308, 48317, 48326, 48334, 48347, 48355, 48394, 48406, 48417, 48431, 48445, 48465, 48475]
```

2026-11-25 48,052 → 2026-12-24 48,475（+423）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4414256f985f` · [字段定义](../../DATASET.md)*
