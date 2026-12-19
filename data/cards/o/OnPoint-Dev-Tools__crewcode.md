# OnPoint-Dev-Tools/crewcode

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/OnPoint-Dev-Tools/crewcode) · [官网](https://crewcode.logixhub.icu/) · 组织维护

**开发者在单窗口并行运行与监督多个 AI 编码代理的桌面环境**

面向以仓库为中心、代理为先的开发者的开源桌面 ACE：在一个窗口内并行运行多个 AI 编码代理，每个代理在独立 git worktree 中工作，集成聊天、真实终端、代码编辑器与 Mission Control 监督面板。支持混合接入 Claude Code、Codex、Ollama 等多种提供方，会话中途切换提供方时生成 hand-off 摘要以延续上下文，并通过 gh 集成完成提交、审查与 PR 流程。Linux 提供 AppImage 与原生包管理器安装；远程/Hub 功能为标注有限制的预览特性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单窗口并行运行多个 AI 编码代理，各代理在独立 git worktree 中隔离工作
- 会话中途切换提供方时生成 hand-off 摘要延续上下文
- 本地插件平台：面板、MCP 服务器声明与自定义代理提供方（mock/exec/http 运行时）
- provider-neutral 实时语音层，可选 GPT Realtime、xAI Voice 或本地 Parakeet+Kokoro

## 适用场景

- 在真实仓库上并行运行多个编码代理并统一监督其进度
- 在应用内审查 AI 生成改动、处理合并冲突并创建/合并 PR
- 通过 Hub 或 brain 在浏览器或其他设备上继续未完成的代理会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **CrewCode is the control center for multi-agent software development.**
> L25: CrewCode is a desktop development environment that runs multiple AI coding agents in parallel within a single windo
> L47: - Run **CrewCoder agent**, **Claude Code agent**, **Codex**, **OpenCode**, **pi**, **Ollama**, **Hermes**, **OpenRo

## 星数曲线

```mermaid
xychart-beta
    title "OnPoint-Dev-Tools/crewcode 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-19"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 25]
```

2026-11-20 22 → 2026-12-19 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8072d9a09977` · [字段定义](../../DATASET.md)*
