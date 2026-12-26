# jyjeanne/crustly

⭐ 30 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/jyjeanne/crustly) · [官网](https://crates.io/crates/crustly) · 个人维护

**Rust 编写的终端 AI 编码助手，支持本地 LLM 保隐私**

Rust 编写的终端 AI 编码助手：读取代码、编辑文件、执行命令，风险操作前等待批准（写文件前显示 diff，自主级别可切换）。支持本地模型为一级公民：Ollama 原生 API、llama.cpp 进程内加载 .gguf、OpenAI 兼容端点（Strata/vLLM/LM Studio 等），以及 Anthropic/OpenAI/Gemini/Azure/Qwen 云端，可配置本地主用+云端 fallback（切换时警告数据离开本机）。针对本地模型处理小上下文窗口（32k 以下精简工具集）、慢生成与后台下载。含 28 个内置工具、MCP 扩展、子 Agent、长期记忆与 git undo。项目声明尚未 production-ready。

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

- 本地模型一级支持：Ollama 原生 API、llama.cpp 进程内、OpenAI 兼容端点
- 每次工具调用一行可视化，写入前 diff 审批，不可误触的批准机制
- 小上下文优化：低于 32k tokens 自动精简工具与提示词并压缩历史
- 28 个内置工具 + MCP 服务器扩展 + 子 Agent（explorer/implementer/reviewer）

## 适用场景

- 在终端里通过对话让 AI 读写代码并自动运行项目检查
- 离线/隐私场景下用本地 LLM 完成编码任务
- 本地模型为主、云端 API 为 fallback 的混合配置
- 通过 /git undo 回滚 AI 做的修改，控制风险

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A fast AI coding assistant for your terminal, written in Rust.
> L23: Crustly reads your code, edits files and runs commands from a chat in your
> L31: > **Status:** the project is under active development, and not yet

## 星数曲线

```mermaid
xychart-beta
    title "jyjeanne/crustly 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-27 28 → 2026-12-26 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9e2a412d6cf9` · [字段定义](../../DATASET.md)*
