# FlamxGames/godot-ai-assistant-hub

⭐ 323 · GDScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/FlamxGames/godot-ai-assistant-hub) · 个人维护

**在 Godot 编辑器中嵌入 AI 助手的插件：读写代码与场景**

一个 Godot 插件，在编辑器中嵌入 LLM 助手，提供两种工作流：基于工具的多步骤任务（创建/编辑脚本、场景、资源、文件等 29 个工具）和 Quick Prompts 定向代码编辑。插件本身不运行模型，而是作为 Godot 与 LLM 提供方之间的接口，本地优先（如 Ollama），也可接远程服务。提供三级工具权限（Allow/Ask/Hide）控制助手能力。注意：README 声明项目当前无人维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 29 个工具覆盖代码、场景、资源、文件、项目操作
- 三级工具权限控制（Allow/Ask/Hide）与按助手类型分配工具集
- Quick Prompts 可将生成的代码直接插入 Godot 代码编辑器
- 支持 Ollama、llama.cpp、Gemini、Jan、OpenRouter 等多个 LLM 提供方

## 适用场景

- 在 Godot 编辑器里让本地 LLM 生成和修改 GDScript 代码
- 用带工具调用能力的模型自动编辑场景节点与属性
- 团队只有一台可运行 LLM 的电脑时通过 IP 远程调用

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: A Flexible Godot Plugin for AI Assistants
> L31: This plugin does not run LLM models directly, but acts as an interface between Godot and your LLM provider. There a
> L120: |LLM Provider|Chat|Tools|Quick Prompts|Reasoning Levels|Context usage indicator|Set Context Length|

## 星数曲线

```mermaid
xychart-beta
    title "FlamxGames/godot-ai-assistant-hub 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30"]
    y-axis "stars" 317 --> 324
    line [319, 318, 319, 321, 322, 323, 322, 321, 322, 323, 323]
```

2026-10-28 319 → 2026-11-30 323（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dd92527f1f3d` · [字段定义](../../DATASET.md)*
