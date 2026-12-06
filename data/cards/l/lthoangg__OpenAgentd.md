# lthoangg/OpenAgentd

⭐ 219 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/lthoangg/OpenAgentd) · [官网](https://openagentd.dev) · 个人维护

**本地运行的编码 agent 桌面应用，全程展示工具调用与改动**

OpenAgentd 是在自己机器上运行编码 agent 的桌面应用：给定文件夹与任务，agent 会规划、读写文件、运行测试，用户可查看每次工具调用的参数与耗时、每个 diff 和成本。提供 Plan/Code 两种模式、MCP 服务器接入、子 agent 分工、手机端远程查看与审批，后端为单一 Rust 二进制。模型通过 19 个内置 provider、已有订阅或任意 OpenAI 兼容本地服务器接入，会话与遥测保留在本机。CLI 模式支持管道输入、脚本与 CI 使用；服务器模式无内置 TLS，暴露到外网需自行加反向代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个内置模型 provider，支持 API key、订阅登录与 OpenAI 兼容本地服务器
- Plan mode 只读探索并生成可评论、可批准的计划
- 多 agent 协作：主 agent 把任务分派给子 agent 会话并汇总报告
- CLI server 模式支持管道输入、JSON 输出、退出码与定时任务

## 适用场景

- 让 agent 在本地仓库中改代码、跑测试，改动留在未提交状态供审查
- 在手机上查看和审批家中电脑上运行的 agent 会话
- 在 CI 或脚本中用 agentd run 做代码审查与摘要

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L15: **OpenAgentd is a desktop app for running a coding agent on your own machine.** You give it a folder and a task. It
> L26: - **Your models, your keys.** 19 built-in providers: Anthropic, OpenAI, Gemini, OpenRouter, Bedrock, DeepSeek and m
> L29: - **Local-first, and small.** A single native Rust backend: a 46 MB binary that starts in about 50 ms. Sessions, se

## 星数曲线

```mermaid
xychart-beta
    title "lthoangg/OpenAgentd 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-21", "2026-11-25", "2026-12-04", "2026-12-06"]
    y-axis "stars" 211 --> 220
    line [212, 217, 216, 217, 216, 217, 218, 219, 219]
```

2026-11-06 212 → 2026-12-06 219（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d606ff1ad395` · [字段定义](../../DATASET.md)*
