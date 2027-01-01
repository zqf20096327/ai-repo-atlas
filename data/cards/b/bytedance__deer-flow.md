# bytedance/deer-flow

⭐ 88,221 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/bytedance/deer-flow) · [官网](https://deerflow.tech) · 组织维护 · 中文 README

**开源 SuperAgent 运行时：编排子代理完成长时研究/编码/创作任务**

DeerFlow 是字节跳动开源的 SuperAgent harness，基于 LangGraph 与 LangChain 构建，提供文件系统、记忆、技能、沙箱执行与子代理规划派生等基础设施，可运行数分钟到数小时的分层任务。前身是 Deep Research 框架，2.0 为完全重写。通过 make setup 交互式向导写配置，支持 Docker 启动（推荐）或本地运行（需 Node.js 22+、pnpm、uv、nginx）。需配置模型凭据方可调用模型；默认关闭运行时工具审批，文档提示仅在本地可信环境运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 2,457 位贡献者
- 涨星:近 1 天 **+72**(自 20261016 起算)
- 安装:npm 包 `@minimax-ai/code` 月下载 57,110
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 基于 LangGraph/LangChain 的 agent 运行时，内置文件系统、记忆、技能与沙箱执行
- 支持子代理派生、MCP 服务器、扩展目录与定时任务
- 模型无关：任何 OpenAI 兼容 API 的 LLM 均可接入
- 集成 Feishu/Slack/Telegram/Discord/DingTalk 等 IM 通道与 GitHub 事件驱动

## 适用场景

- 长周期深度研究并生成报告或幻灯片
- 让 agent 执行代码、跑数据管线、搭仪表盘
- 通过 IM 通道接入事件驱动的 agent 团队

## 场景标签

`Agent 框架` `多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L10: DeerFlow (**D**eep **E**xploration and **E**fficient **R**esearch **Flow**) is an open-source **super agent harness
> L100: DeerFlow 2.0 is no longer a framework you wire together. It's a super agent harness — batteries included, fully ex

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/deer-flow 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 85847 --> 88436
    line [86062, 86102, 86135, 86166, 86186, 86243, 86327, 86361, 86380, 86405, 86425, 86486, 86519, 86576, 86604, 86629, 86649, 86684, 86705, 86742, 86761, 86785, 86806, 86835, 87451, 87796, 88221]
```

2026-12-03 86,062 → 2027-01-01 88,221（+2,159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b988c5ff29eb` · [字段定义](../../DATASET.md)*
