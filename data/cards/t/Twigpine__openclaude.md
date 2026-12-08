# Twigpine/openclaude

⭐ 34,683 · TypeScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/Twigpine/openclaude) · [官网](https://openclaude.twigpine.com) · 组织维护

**终端编码 Agent CLI：一套工作流接入云端与本地模型后端**

开源的 coding-agent 命令行工具，在单一终端工作流中提供 prompts、文件/bash 工具、grep/glob、agents、tasks、MCP、slash 命令与流式输出；通过 /provider 进行引导式后端配置并保存 profile，支持会话恢复/fork、后台会话（--bg/ps/logs/wait/attach/agents）与 VS Code 扩展。需要 Node.js >=24.22.1，npm 全局安装，也提供 AUR 包；ripgrep 缺失时需系统级安装。面向在终端使用多种模型后端进行编码工作的开发者。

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

- 一套 CLI 覆盖云端 API 与本地模型后端，/provider 保存配置 profile
- 编码 Agent 工具集：bash、文件工具、grep/glob、agents、MCP、web 搜索
- 后台会话管理：--bg 分离运行、ps/logs/wait/attach、agents 派发与权限/模型旗标
- 会话恢复、fork 分支与基于后台模型的深度会话搜索

## 适用场景

- 在终端用同一套工具流切换不同云端或本地模型后端写代码
- 用后台会话跑长时非交互编码任务并在 CI 中等待结果
- 通过 MCP 与自定义 agents 扩展编码工作流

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
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 34272 --> 34708
    line [34308, 34316, 34335, 34347, 34360, 34375, 34382, 34398, 34405, 34420, 34425, 34452, 34475, 34485, 34500, 34538, 34550, 34561, 34568, 34590, 34607, 34627, 34652, 34658, 34666, 34672, 34672]
```

2026-11-08 34,308 → 2026-12-08 34,672（+364）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e91c5207fd5a` · [字段定义](../../DATASET.md)*
