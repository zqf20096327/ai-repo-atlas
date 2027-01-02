# MoonshotAI/kimi-code

⭐ 8,535 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/MoonshotAI/kimi-code) · [官网](https://www.kimi.com/code/docs/) · 组织维护 · 中文 README

**终端里运行的 AI 编码 agent CLI，读写代码并执行命令**

运行于终端的 AI 编码 agent：读取与编辑代码、执行 shell 命令、搜索文件、抓取网页，并根据执行反馈选择下一步。默认接入 Moonshot AI 的 Kimi 模型，也可配置其他兼容 provider。单二进制分发，无需 Node.js；通过 OAuth 或 Moonshot 开放平台 API key 登录。支持视频输入、对话式 MCP 配置、插件市场、coder/explore/plan 子代理、生命周期钩子，以及经 Agent Client Protocol 被 Zed/JetBrains 等 IDE 驱动。开发需 Node.js ≥ 24.16.0 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制安装，无需 Node.js 配置
- 支持视频输入并转化为可执行结果
- 对话式添加与认证 MCP 服务器（/mcp-config）
- 内置 coder/explore/plan 子代理并行工作，支持 ACP 被 IDE 驱动

## 适用场景

- 在终端中让 agent 阅读项目并解释或修改代码
- 通过屏幕录制演示让 agent 生成工作代码
- 在 Zed/JetBrains 中驱动 CLI 会话完成编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Kimi Code CLI is an AI coding agent that runs in your terminal — it can read and edit code, run shell commands, sea
> L12: ## Install
> L57: - **Single-binary distribution.** Install with one command: no Node.js setup, PATH gymnastics, or global module con

## 星数曲线

```mermaid
xychart-beta
    title "MoonshotAI/kimi-code 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8325 --> 8553
    line [8344, 8352, 8361, 8362, 8367, 8384, 8395, 8407, 8415, 8425, 8431, 8444, 8448, 8459, 8461, 8466, 8470, 8479, 8480, 8486, 8492, 8497, 8504, 8528, 8534, 8534]
```

2026-12-03 8,344 → 2027-01-02 8,534（+190）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `639196befb57` · [字段定义](../../DATASET.md)*
