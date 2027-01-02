# pibotspace/PiBot

⭐ 1,085 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/pibotspace/PiBot) · [官网](https://pibot.space) · 组织维护 · 中文 README

**本地优先的桌面端 AI Bot 团队编排客户端**

开源 Electron 桌面应用：在群聊中编排多个 AI Bot（可接入 Claude Code、Codex、Cursor 等），由协调者拆分编码/测试等任务并汇总结果，配统一策略引擎审查工具调用、默认沙箱执行命令。支持本地语音对话、桌面/浏览器操作（Rust 引擎 Skydive）、MCP 与知识库集成、Android/iOS 端到端加密审批。附 Node+pnpm 源码构建流程，无遥测，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群聊中多 Bot 分工协作，协调者分配任务并汇总结果
- 统一策略引擎跨 Bot 审查工具调用，命令默认沙箱运行
- 本地语音对话与电脑/浏览器操作（Skydive 引擎）
- 手机端（Android/iOS TestFlight）远程审批

## 适用场景

- 让一个 Bot 写代码、另一个跑测试，在群聊里审阅计划
- 外出时通过手机批准或拒绝 Bot 的操作
- 用本地模型（Ollama）或自带 API key 运行任务

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Pi Bot is an open-source desktop app for running a team of AI Bots on your computer.**
> L30: Pi Bot lets you bring Claude Code or Codex into a group chat, split work across Bots and review results on your own
> L119: The agent kernel is pi, pinned as an npm dependency and

## 星数曲线

```mermaid
xychart-beta
    title "pibotspace/PiBot 星数(近 15 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1004 --> 1090
    line [1011, 1019, 1024, 1025, 1027, 1032, 1042, 1051, 1062, 1066, 1067, 1073, 1078, 1083, 1083]
```

2026-12-18 1,011 → 2027-01-02 1,083（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3a59edbdfd86` · [字段定义](../../DATASET.md)*
