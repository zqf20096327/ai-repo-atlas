# Balanov/shim

⭐ 85 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Balanov/shim) · [官网](https://balanov.pro/shim/) · 个人维护

**终端里的本地优先 AI harness：接任意模型、MCP 与技能**

面向偏好终端的用户，Shim 定位为终端、模型 API、MCP 服务器与 Agent Skills 之间的适配器：单个静态二进制、零运行时依赖、无遥测。自然语言经白名单路由翻译为命令（变更类命令需确认），也提供完整脚本化 CLI；支持 OpenAI 兼容与 Anthropic 适配器及多个预设 provider，MCP 支持 stdio 与 Streamable HTTP，技能按需懒加载 SKILL.md。默认 ask 权限模式，含只读/自动模式与工作区路径防护。README 声明其非推理引擎、非 OS 沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个静态二进制，零运行时依赖（仅 Go 标准库），无 TUI/守护进程
- 自然语言经白名单路由翻译为 CLI 命令，变更操作需确认
- 原生 OpenAI 兼容与 Anthropic 适配器，预设 ollama/lmstudio/llamacpp 等接入
- MCP over stdio 与 Streamable HTTP，SKILL.md 按目录懒加载

## 适用场景

- 在终端里用自然语言配置和管理多个模型与 MCP 工具
- 接入本地推理服务器（Ollama/LM Studio/llama.cpp）离线使用
- 统一管理 Agent Skills 并按权限模式控制 agent 行为

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: SHIM — any model, any tool, just type. One small adapter between the terminal, models, MCP, Skills and tools.
> L2:  A tiny, local-first AI harness for people who prefer a terminal.
> L24: **Shim is the small adapter between you and all of that.**
> L117: “Any model” means any model exposed through a supported HTTP API. GGUF and other local weights run through Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/shim 星数(近 6 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-02"]
    y-axis "stars" 75 --> 203
    line [192, 193, 94, 88, 85, 85]
```

2026-11-14 192 → 2026-12-02 85（-107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ddf12b2efe8f` · [字段定义](../../DATASET.md)*
