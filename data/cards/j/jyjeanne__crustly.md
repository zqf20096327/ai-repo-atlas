# jyjeanne/crustly

⭐ 30 · Rust · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/jyjeanne/crustly) · [官网](https://crates.io/crates/crustly) · 个人维护

**Rust 编写的终端 AI 编码助手，支持本地 LLM 与隐私优先**

Crustly 是以 Rust 编写的终端（TUI）AI 编码助手，可读取代码、编辑文件并运行命令，每次风险操作前请求批准。提供 Ask/Code 模式、Architect/Editor 双模型流程、计划模式、变更后自动验证、Git 检查点与撤销、截图视觉调试、项目知识文件（AGENTS.md）与跨会话记忆。模型接入覆盖本地（Ollama 原生 API、llama.cpp 进程内加载 .gguf、OpenAI 兼容端点）与云端（Anthropic/OpenAI/Gemini/Azure/Qwen），针对小上下文窗口做提示与消息压缩。项目自述处于活跃开发中、尚未 production-ready。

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

- 每个工具调用独立展示，写文件前显示 diff 并需批准
- 本地模型为一等公民：Ollama 原生 API、llama.cpp 进程内加载、下载与切换不离开终端
- 32,768 token 以下自动精简工具集与系统提示并压缩旧消息
- 28 个内置工具，支持 MCP 服务器扩展、技能与子代理

## 适用场景

- 在终端内通过对话让 AI 读取代码、修改文件并执行验证
- 用本地模型处理私有代码库，数据不离开本机
- 本地模型为主、云端模型作 fallback 的混合使用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A fast AI coding assistant for your terminal, written in Rust.
> L23: Crustly reads your code, edits files and runs commands from a chat in your
> L109: |Start with local models easily|Ollama|Your machine|

## 星数曲线

```mermaid
xychart-beta
    title "jyjeanne/crustly 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-21", "2026-12-23", "2026-12-27"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-28 28 → 2026-12-27 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `799f2c11c979` · [字段定义](../../DATASET.md)*
