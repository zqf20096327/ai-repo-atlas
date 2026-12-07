# FAJRIAG/ferox

⭐ 9 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/FAJRIAG/ferox) · 个人维护

**面向开发者的 Rust 原生通用 agentic CLI，接入任意 OpenAI 兼容 LLM 提供方**

单一 Rust 二进制（约 5.5 MB，无需 Node.js/Python）构成的 agentic coding CLI，通过 OpenAI 兼容接口连接任意 LLM 提供方。提供 TUI/REPL/Headless 三种运行界面，内置 20 个专家 skill 并支持从 skills.sh 目录安装，附带 11 个内置 agent 工具、subagent 与 MCP server 集成。执行 bash 命令时提供 OS 级沙箱（macOS Seatbelt、Linux Bubblewrap、Windows 策略）与细粒度权限确认机制，支持会话恢复与上下文自动压缩。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一原生二进制，无需 Node.js/Python 依赖，支持 macOS/Linux/Windows 多架构
- 内置 9 个 LLM 提供方预设（OpenAI/Anthropic/Gemini/OpenRouter/Groq/DeepSeek/Ollama/LM Studio/custom），支持任意 OpenAI 兼容端点
- 内置 20 个 skill，支持从 skills.sh/GitHub 安装并即时生效
- OS 级沙箱（Seatbelt/Bubblewrap）与 AUTO/CONFIRM 权限模式，bash 执行支持环境变量过滤

## 适用场景

- 在终端中用自然语言驱动 agent 完成代码编辑与命令执行
- 通过 Ollama/LM Studio 使用本地模型进行 agentic 编程
- 在慢速 SSH 或管道自动化场景下以 headless/REPL 模式运行 agent 任务
- 为 agent 安装领域技能扩展其工作流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Universal Agentic Coding CLI dalam Rust** — satu binary native (~5,5 MB, tanpa dependensi Node.js/Python) yang bis
> L114: `ferox` tidak menanam (hardcode) endpoint pribadi atau kredensial apa pun. Semua preset berikut tersedia langsung 
> L130: `ferox` menyediakan 3 antarmuka yang seluruhnya memakai satu mesin eksekusi inti (`run_turn` + `dispatch_slash_com

## 星数曲线

```mermaid
xychart-beta
    title "FAJRIAG/ferox 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 6 --> 10
    line [7, 9, 9]
```

2026-12-02 7 → 2026-12-07 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ce333344be89` · [字段定义](../../DATASET.md)*
