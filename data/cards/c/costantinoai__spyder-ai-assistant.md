# costantinoai/spyder-ai-assistant

⭐ 12 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/costantinoai/spyder-ai-assistant) · [官网](https://pypi.org/project/spyder-ai-assistant/) · 个人维护

**Spyder IDE 的本地 AI 助手插件：聊天、内联补全与内核变量检查**

以 pip 包形式安装到 Spyder 6+ 环境的 AI 助手插件，提供聊天面板、编辑器内 ghost-text 内联补全（Tab/Alt+Right/Esc 等快捷键）以及对 IPython 内核的实时检查——模型可读取 traceback、控制台输出与变量（含数组/DataFrame），且只读不执行代码。模型经 Ollama 本地运行，OpenAI-compatible 端点可选配置。同时将 Spyder 暴露为 MCP 服务器（127.0.0.1:8769），供 Claude Code、Codex、OpenCode 等编码代理读取编辑器状态、执行文件编辑（需 preview+confirm 两步）。License 为 CC BY-NC 4.0，仅限非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内联 ghost-text 补全：Tab 接受、Alt+Right 逐词接受、按需触发快捷键
- 聊天可读取实时内核变量、traceback 与控制台输出，仅只读不执行代码
- 内置 MCP 服务器：编码代理可读编辑器/控制台，编辑需 preview 后 confirm 且校验文档哈希
- 项目文件与 git 只读访问，限制在项目目录内并跳过 .git 等目录

## 适用场景

- 在 Spyder 里写代码时获得行内补全建议
- 让 AI 读取当前变量和 traceback 来解释和修复报错
- 让 Claude Code/Codex 等代理通过 MCP 操作打开的 Spyder 编辑器
- 用本地 Ollama 模型避免代码上传云端

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: An AI assistant for Spyder that runs on your own machine. Chat about your code, get inline completions as you type, 
> L67: Ask about an error or a variable and the model can read the latest traceback, recent console output and the variabl
> L83: While Spyder runs it serves MCP at `http://127.0.0.1:8769/mcp`, so coding agents can read your editor and consoles 

## 星数曲线

```mermaid
xychart-beta
    title "costantinoai/spyder-ai-assistant 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-07 10 → 2026-12-24 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8934f750f07a` · [字段定义](../../DATASET.md)*
