# whyiyhw/seek

⭐ 24 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/whyiyhw/seek) · [官网](https://seek.whyiyhw.com) · 个人维护 · 中文 README

**本地编码 agent 平台：单 Go 二进制，DeepSeek 优先**

以单个静态 Go 二进制分发的本地编码 agent 平台：可在终端 TUI、浏览器、IDE（ACP）与无头模式运行；支持 /plan 计划审批门、并行 git worktree 子代理团队、基于系统定时器的无人值守任务与三层记忆。自带 /distill 将会话提炼为 SKILL.md 技能，兼容 Anthropic Agent Skills 格式，内置 MCP 客户端。计费采用自带密钥的多成本通道，DeepSeek 优先，GLM、OpenAI/Anthropic/Gemini 及 OpenAI 兼容端点为后备通道。仅提供源码构建与 release 二进制安装方式，无 seek 运营后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态 Go 二进制（约 6 MB），无守护进程与遥测
- /plan 计划门控与并行 git worktree 子代理团队
- /distill 将会话提炼为可审阅的 SKILL.md 技能
- 多成本通道路由：DeepSeek 优先，子代理可用更便宜通道

## 适用场景

- 在终端或 IDE 中以自然语言驱动编码 agent 修改代码库
- 无人值守运行定时任务并推送结果到手机
- 用低成本通道运行探索类子代理、高配通道执行编写
- 从既有会话提炼可复用的 agent 技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Not an agent demo — a local agent platform: drive it from a terminal, browser, IDE, or a headless fleet; it distill
> L15: - **Cost lanes.** Bring your own key: **DeepSeek-first** per-token (measured 95–97% prefix-cache hits) · **GLM** on

## 星数曲线

```mermaid
xychart-beta
    title "whyiyhw/seek 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-20 24 → 2026-12-19 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e9aa4f0aec0a` · [字段定义](../../DATASET.md)*
