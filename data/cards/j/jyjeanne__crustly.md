# jyjeanne/crustly

⭐ 30 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/jyjeanne/crustly) · [官网](https://crates.io/crates/crustly) · 个人维护

**终端里的 Rust 编写的本地优先 AI 编码助手**

用 Rust 编写的终端 AI 编码助手：在聊天中读取代码、编辑文件、运行命令，执行风险操作前先征求用户批准。支持本地推理（Ollama 原生 API、llama.cpp 进程内加载 .gguf、Strata/LM Studio 等 OpenAI 兼容服务器）与云 API（Anthropic、OpenAI、Gemini、Azure、Qwen），可配置主备 provider 并在对话将离开本机时提醒。针对本地模型的小上下文窗口做工具与提示精简。提供 26 个内置工具、长期记忆、计划模式、子代理与技能扩展。项目处于开发阶段，尚未达到生产可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Ollama 原生 provider：上下文/keep_alive 控制、模型内切换与下载
- llama.cpp 进程内加载 .gguf，无需服务器
- 26 个内置工具、MCP 扩展、长期记忆与子代理
- 风险操作多级审批机制（Interactive/AutoPlan/FullAuto）

## 适用场景

- 在终端中让 AI 读取、编辑代码并运行命令
- 用本地模型进行隐私优先的编码辅助
- 本地模型为主、云 API 作故障回退的混合配置
- 用 /review 多轮检查 diff 或 PR

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A fast AI coding assistant for your terminal, written in Rust.
> L23: Crustly reads your code, edits files and runs commands from a chat in your

## 星数曲线

```mermaid
xychart-beta
    title "jyjeanne/crustly 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-11-25 27 → 2026-12-24 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c1683de8ef45` · [字段定义](../../DATASET.md)*
