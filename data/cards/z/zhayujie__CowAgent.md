# zhayujie/CowAgent

⭐ 48,258 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zhayujie/CowAgent) · [官网](https://cowagent.ai) · 个人维护 · 中文 README

**可多渠道接入的个人 AI Agent，规划任务并运行工具技能**

开源个人 AI Agent 与 Agent Harness：核心机制包括任务规划循环（分解任务、迭代调用工具直至达成目标）、多 Agent 协作、三层记忆架构（上下文→每日→长期，含夜间 Deep Dream 蒸馏）、自动整理的 Markdown 知识库与知识图谱、以及对话中自动复盘的自我演进。模型层支持多家供应商在 Web 控制台一键切换，渠道层接入 Web、微信、飞书、钉钉、Telegram 等。部署方式包括一行脚本源码安装、Docker、桌面客户端、移动应用与云服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 22,157 位贡献者
- 涨星:近 1 天 **+13**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- 任务规划循环：分解复杂任务并迭代调用工具执行
- 三层长期记忆架构 + Deep Dream 夜间蒸馏 + 关键词与向量混合检索
- MCP 协议集成，支持 stdio/SSE 传输与热重载
- 多渠道并行接入（Web、微信、飞书、Telegram 等）与多 Agent 协作

## 适用场景

- 在微信/飞书等 IM 中 24/7 运行个人助理，处理日常任务
- 用自然语言让 Agent 操作文件、终端与浏览器自动化
- 从对话中自动沉淀个人知识库与记忆
- 组建多 Agent 团队分工协作完成复杂任务

## 场景标签

`AI 助手` `Agent 记忆` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: **CowAgent** is your own open-source personal AI agent. It plans tasks proactively, uses tools, skills and MCP, and
> L53: CowAgent is a complete **Agent Harness**: messages flow in through **Channels**; the **Agent Core** plans and reaso
> L123: CowAgent supports all mainstream LLM providers. **Chat, vision, image generation, ASR/TTS, and embeddings** can ea

## 星数曲线

```mermaid
xychart-beta
    title "zhayujie/CowAgent 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 47483 --> 48328
    line [47553, 47836, 47870, 47879, 47900, 47918, 47932, 47945, 47953, 47978, 47997, 48011, 48022, 48030, 48044, 48052, 48075, 48091, 48116, 48124, 48136, 48152, 48175, 48201, 48225, 48241, 48258]
```

2026-11-07 47,553 → 2026-12-07 48,258（+705）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cd960450fbc2` · [字段定义](../../DATASET.md)*
