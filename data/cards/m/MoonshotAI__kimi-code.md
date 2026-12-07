# MoonshotAI/kimi-code

⭐ 8,367 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/MoonshotAI/kimi-code) · [官网](https://www.kimi.com/code/docs/) · 组织维护 · 中文 README

**终端内运行的 AI 编码 agent CLI，读写代码并执行任务**

在终端运行的 AI 编码 agent：可读取与编辑代码、运行 shell 命令、搜索文件、抓取网页，并根据执行反馈决定下一步。默认接入 Moonshot AI 的 Kimi 模型，也可配置其他兼容 provider。分发形式为单二进制文件，官方脚本一键安装，无需 Node.js；支持对话式配置 MCP 服务器、从 marketplace 安装插件、内置 coder/explore/plan 子 agent 并行工作，并可通过 ACP 协议由 Zed、JetBrains 等编辑器驱动会话。开发需 Node.js ≥24.16.0 与 pnpm。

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

- 单二进制分发，一条命令安装，无需 Node.js 环境
- 对话式添加/编辑/认证 MCP 服务器（/mcp-config）
- 内置 coder、explore、plan 子 agent，隔离上下文并行执行
- 通过 ACP 协议接入 Zed、JetBrains 等编辑器

## 适用场景

- 在终端里让 agent 阅读、修改项目代码并执行 shell 命令
- 把屏幕录制视频交给 agent 转化为代码或处理脚本
- 在 Zed/JetBrains 编辑器中直接驱动 CLI agent 会话
- 从 marketplace 或 GitHub 仓库安装技能与 MCP 服务器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Kimi Code CLI is an AI coding agent that runs in your terminal — it can read and edit code, run shell commands, sea
> L59: - **AI-native MCP configuration.** Add, edit, and authenticate Model Context Protocol servers conversationally with

## 星数曲线

```mermaid
xychart-beta
    title "MoonshotAI/kimi-code 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7964 --> 8403
    line [8000, 8177, 8196, 8201, 8216, 8226, 8232, 8242, 8246, 8253, 8263, 8273, 8275, 8278, 8283, 8292, 8307, 8317, 8319, 8329, 8337, 8344, 8352, 8361, 8362, 8367]
```

2026-11-07 8,000 → 2026-12-07 8,367（+367）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `669efb80d741` · [字段定义](../../DATASET.md)*
