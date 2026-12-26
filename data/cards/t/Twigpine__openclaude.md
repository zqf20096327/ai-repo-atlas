# Twigpine/openclaude

⭐ 34,879 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Twigpine/openclaude) · [官网](https://openclaude.twigpine.com) · 个人维护

**接多家云/本地模型的终端编码代理 CLI**

开源的编码代理命令行工具，支持通过 OpenAI 兼容 API、Gemini、GitHub Models、Codex OAuth、Ollama、Atomic Chat 等后端运行，统一终端工作流：提示词、bash/文件工具、grep/glob、子 agent、任务、MCP、斜杠命令与流式输出。通过 /provider 命令引导配置并保存供应商档案；支持会话恢复/分叉、后台会话管理（ps/wait/logs/kill/attach）与后台 agent 派发。需 Node.js >=24.22.1，npm 全局安装，另提供 VS Code 扩展与 AUR 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.3 天,年发版 45,160 位贡献者
- 涨星:近 1 天 **+33**(自 20261016 起算)
- 安装:npm 包 `@twigpine/openclaude` 月下载 1,322
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 单一 CLI 跨云 API 与本地模型后端，/provider 引导配置并保存档案
- 编码代理工具集：bash、文件工具、grep/glob、agents、tasks、MCP、web 工具
- 会话恢复与分叉（--resume/--continue/--fork-session）及会话管理
- 后台会话（--bg/ps/wait/logs/kill）与后台 agent 派发

## 适用场景

- 在终端用同一套工作流接入不同云/本地模型做编码代理
- 用后台会话跑长时间代理任务并集成到 CI 脚本
- 通过 MCP 与自定义 agent 配置扩展编码工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: OpenClaude is an open-source coding-agent CLI for cloud and local model providers.
> L9: Use OpenAI-compatible APIs, Gemini, GitHub Models, Codex OAuth, Codex, Ollama, Atomic Chat, and other supported back
> L101: - One CLI across cloud APIs and local model backends — no per-provider tooling

## 星数曲线

```mermaid
xychart-beta
    title "Twigpine/openclaude 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 34518 --> 34911
    line [34550, 34561, 34568, 34590, 34607, 34627, 34652, 34658, 34666, 34672, 34683, 34702, 34722, 34743, 34767, 34778, 34802, 34809, 34821, 34830, 34837, 34850, 34857, 34868, 34877, 34879, 34879]
```

2026-11-27 34,550 → 2026-12-26 34,879（+329）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ecacfef6a2d7` · [字段定义](../../DATASET.md)*
