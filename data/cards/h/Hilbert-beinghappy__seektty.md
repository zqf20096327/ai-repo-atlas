# Hilbert-beinghappy/seektty

⭐ 181 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Hilbert-beinghappy/seektty) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供的 Claude Code 风格终端工作区界面**

SeekTTY 是一个终端界面插件，以 dsh plugin Bundle 形式接入 DeepSeek Harness（当前测试版本 0.2.0-rc.2），在单个终端工作区内提供会话管理、Agent 预设、模型与权限切换、MCP 服务器、插件/技能中心、文件浏览与转录回放等操作；运行时状态仍由 Harness 持有，能力目录从运行中的 Harness 动态发现。可选 Clarify 插件提供 /clarify 引导式需求澄清工作流。依赖 Node.js 22.19+，经 pnpm 全局安装，支持 Windows/macOS/Linux 与 VS Code 主题导入、中英文切换。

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

- 从运行中的 Harness 动态发现模型、Provider、Agent 预设、Skills 与 MCP 服务器
- Clarify/Plan 工作流：/clarify 逐题澄清需求并生成 Draft，再交由原生 /plan 生成实施计划
- 全屏与终端原生双模式，支持 tmux 滚动、转录回放与图片附件
- VS Code 主题导入、调色板生成、NO_COLOR 支持与实时中英文切换

## 适用场景

- 在终端中管理 DeepSeek Harness 的编码 Agent 会话与子 Agent 审批
- 用 /clarify 引导式问答明确需求后再生成实施计划
- 在 tmux/透明终端环境下浏览、导出与回放 Agent 对话记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A terminal workspace for DeepSeek Harness.
> L29: Run `deepseek` from a project directory to use the native Agent, Session, model, permission, Settings, Profile, plu
> L31: Models, Providers, Agent Presets, permissions, commands, tools, Settings, Skills, MCP servers, and marketplace sour

## 星数曲线

```mermaid
xychart-beta
    title "Hilbert-beinghappy/seektty 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-25", "2026-12-27"]
    y-axis "stars" 180 --> 193
    line [192, 182, 181, 181]
```

2026-11-28 192 → 2026-12-27 181（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `44421b4e4aa7` · [字段定义](../../DATASET.md)*
