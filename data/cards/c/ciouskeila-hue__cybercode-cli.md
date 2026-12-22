# ciouskeila-hue/cybercode-cli

⭐ 46 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ciouskeila-hue/cybercode-cli) · 个人维护 · 中文 README

**终端里的开源 AI 编码 Agent CLI，基于 Claw Code 发行**

Claw Code 项目（v0.1.210，MIT）的重命名发行版，以 Rust workspace 实现终端编码 Agent：提供交互式 REPL 与一次性 prompt 模式，可读取编辑文件、运行 shell 命令、搜索代码，按 read-only/workspace-write/danger-full-access 三种权限模式控制操作；支持会话恢复、JSON 输出用于自动化、插件/skills/MCP，以及 /doctor 环境自检。需 Rust 工具链从源码构建；上游自述为 agent-managed exhibit，非打磨完成的生产级产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 终端 REPL 与一次性 prompt 两种使用模式，JSON 输出便于自动化
- read-only/workspace-write/danger-full-access 三级权限模式
- 支持 Anthropic API key、bearer token、代理及任意 OpenAI 兼容端点
- 插件、skills 与 MCP 支持，内置 /doctor 自检

## 适用场景

- 在终端里让 Agent 读取、编辑代码文件并执行 shell 命令
- 接入本地 Ollama / LM Studio / llama.cpp 服务器进行编码任务
- 用 JSON 输出模式把编码 Agent 嵌入自动化脚本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: - Interactive terminal REPL for coding tasks, plus one-shot prompt mode
> L22: - Plugins, skills, and MCP support
> L24: - Works with Anthropic API keys, bearer tokens, proxies, and any

## 星数曲线

```mermaid
xychart-beta
    title "ciouskeila-hue/cybercode-cli 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-13", "2026-12-22"]
    y-axis "stars" 44 --> 47
    line [46, 45, 46, 46]
```

2026-11-23 46 → 2026-12-22 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6217c679df20` · [字段定义](../../DATASET.md)*
