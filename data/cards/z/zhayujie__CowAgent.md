# zhayujie/CowAgent

⭐ 48,639 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zhayujie/CowAgent) · [官网](https://cowagent.ai) · 个人维护 · 中文 README

**个人开源 AI 助手与 Agent Harness：规划任务、调用工具、自进化**

运行于个人电脑、手机与服务器的开源 AI agent：通过 Channels 接入消息，Agent Core 结合长期记忆、知识库与工具技能进行规划推理，模型生成响应后回传原渠道。内置 10+ 工具并原生支持 MCP 协议；记忆采用三级架构并含夜间 Deep Dream 蒸馏；支持多 Agent 协作与多模型路由（对话/视觉/图像/ASR/TTS/嵌入可分属不同厂商）。提供源码一键安装、桌面客户端、移动应用与云实例四种使用方式，数据本地存储并跨设备同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- 任务分解并循环调用工具直至达成目标，支持后台与定时执行、关键步骤审批
- 三级记忆架构（上下文→每日→核心）加 Deep Dream 蒸馏与关键词+向量混合检索
- 原生 MCP 集成（stdio/SSE、热重载），Skill Hub 一键安装技能
- 接入 Web 与 10 余种 IM 渠道，多 Agent 团队协作，可纳入 Claude Code、Codex 等外部 agent

## 适用场景

- 在个人电脑或服务器 24/7 运行 AI 助手，通过微信/Telegram 等渠道随时对话
- 让助手分解并自动执行复杂任务，调用工具与技能完成目标
- 积累个人长期记忆与知识库，形成可浏览的知识图谱
- 在 macOS/Windows/Android 上自动化操作应用界面

## 场景标签

`AI 助手` `Agent 记忆` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L14: **CowAgent** is your own open-source AI agent. It runs on your computer, phone and server, plans and completes task
> L53: CowAgent is a complete **Agent Harness**: messages flow in through **Channels**; the **Agent Core** plans and reaso
> L46: |Models|Claude, GPT, Gemini, DeepSeek, Qwen, GLM, Kimi, MiniMax, Doubao, and more — swap providers from the Web con

## 星数曲线

```mermaid
xychart-beta
    title "zhayujie/CowAgent 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 48158 --> 48682
    line [48201, 48225, 48241, 48258, 48273, 48294, 48308, 48317, 48326, 48334, 48347, 48355, 48394, 48406, 48417, 48431, 48445, 48465, 48475, 48492, 48509, 48522, 48537, 48586, 48619, 48639, 48639]
```

2026-12-04 48,201 → 2027-01-02 48,639（+438）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `491ad944bba1` · [字段定义](../../DATASET.md)*
