# ShenSeanChen/waku-agent

⭐ 2,407 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ShenSeanChen/waku-agent) · [官网](waku.one) · 个人维护 · 中文 README

**本地优先、代码可读的个人 AI 助手 harness**

以可读 Python 代码实现的个人 AI agent harness，围绕五个支柱组织：Harness（终端/仪表盘/语音/Telegram/Discord/WhatsApp 网关与工具）、约 95 行的主循环、记忆（语义+情景+程序化，含是否记忆的 gate 与保留整合）、内置 Eval（确定性测试与 LLM-as-judge 并行，含 release gate）、Always-on 层（事件收件箱、定时器、审批、outbox，`waku serve` 常驻）。记忆为一个 SQLite 文件，提供本地 dashboard 查看消息流转，另提供托管版 agent.waku.one（Elastic License，邀请制预览）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 95 行纯 Python 主循环，代码可逐步阅读
- 语义/情景/程序化三层记忆，gate 决定是否记忆、consolidation 决定保留什么
- 内置确定性测试与 LLM-as-judge 双轨 eval 及 release gate
- always-on 事件先落盘（inbox/timers/outbox），崩溃不丢失

## 适用场景

- 在笔记本电脑上运行属于自己的个人助理并长期积累记忆
- 通过阅读源码学习 agent loop、记忆与 eval 的实现方式
- 让助理常驻响应 Telegram/Slack/GitHub 消息与定时器
- 团队共享一个记忆空间供各 agent 读写

## 场景标签

`AI 助手` `Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L8: serious agent: **Harness · Loop · Memory · Eval/LLM-Ops · Always-on**. No frameworks hiding the good parts.
> L79: **Use the model you already pay for.** Anthropic (default), OpenAI, Gemini, DeepSeek, MiniMax,
> L112: |**Harness**|gateways (terminal, dashboard, voice, Telegram, Discord, WhatsApp) and tools around one loop|architec

## 星数曲线

```mermaid
xychart-beta
    title "ShenSeanChen/waku-agent 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2126 --> 2432
    line [2151, 2158, 2160, 2165, 2167, 2174, 2181, 2185, 2193, 2205, 2207, 2206, 2222, 2260, 2274, 2286, 2290, 2295, 2300, 2336, 2363, 2376, 2385, 2395, 2407, 2407]
```

2026-11-08 2,151 → 2026-12-08 2,407（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ba6859b27214` · [字段定义](../../DATASET.md)*
