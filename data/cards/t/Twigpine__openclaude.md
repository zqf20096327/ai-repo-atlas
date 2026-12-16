# Twigpine/openclaude

⭐ 34,809 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/Twigpine/openclaude) · [官网](https://openclaude.twigpine.com) · 组织维护

**终端编码 Agent CLI，统一接入云与本地 LLM 后端**

开源的编码 Agent 命令行工具，面向开发者：在单一终端工作流中运行 prompt、工具、agent、MCP、slash 命令与流式输出。通过 /provider 命令引导配置提供商并保存 profile，支持会话恢复、分叉、后台会话管理与日志跟踪，内置 VS Code 扩展与像素风陪伴角色。要求 Node.js >=24.22.1，npm 全局安装或 AUR 包安装；ripgrep 缺失时需系统级安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.3 天,年发版 45,160 位贡献者
- 涨星:近 1 天 **+33**(自 20261016 起算)
- 安装:npm 包 `@twigpine/openclaude` 月下载 1,322
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 一个 CLI 覆盖云 API 与本地模型后端，避免逐家安装工具
- 编码 Agent 工作流集成：bash、文件工具、grep、glob、agents、任务、MCP 与 web 工具
- 后台会话管理：--bg 派发、ps/logs/kill/wait/attach 命令与结构化 JSON 结果
- 自带 VS Code 扩展，支持会话恢复与 --fork-session 分支

## 适用场景

- 用单一终端工作流接入多个云/本地 LLM 提供商写代码
- 在 CI 或脚本中派发后台编码 Agent 任务并等待终态
- 管理多会话编码对话的恢复、删除与内容搜索

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: OpenClaude is an open-source coding-agent CLI for cloud and local model providers.
> L9: Use OpenAI-compatible APIs, Gemini, GitHub Models, Codex OAuth, Codex, Ollama, Atomic Chat, and other supported back
> L103: - Coding-agent workflows in one place: bash, file tools, grep, glob, agents, tasks, MCP, and web tools

## 星数曲线

```mermaid
xychart-beta
    title "Twigpine/openclaude 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 34358 --> 34842
    line [34398, 34405, 34420, 34425, 34452, 34475, 34485, 34500, 34538, 34550, 34561, 34568, 34590, 34607, 34627, 34652, 34658, 34666, 34672, 34683, 34702, 34722, 34743, 34767, 34778, 34802]
```

2026-11-17 34,398 → 2026-12-16 34,802（+404）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `95f1d9065207` · [字段定义](../../DATASET.md)*
