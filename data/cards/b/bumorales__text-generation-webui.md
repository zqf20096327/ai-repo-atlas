# bumorales/text-generation-webui

⭐ 437 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/bumorales/text-generation-webui) · [官网](https://bumorales.github.io/text-generation-webui/) · 个人维护

**Windows 本地 LLM 聊天界面：加载 GGUF 等模型并提供 OpenAI 兼容 API**

面向 Windows 10/11 的本地大模型推理与聊天界面：通过 Model 标签加载 GGUF、GPTQ、EXL2 格式模型并设置上下文长度；Character 标签管理角色预设（系统提示、问候语、示例对话），Parameters 标签调整 temperature/top_p；支持 LoRA 微调模型与会话保存/重载；对外暴露 OpenAI 兼容 API 供程序化调用（如批量摘要）；聊天记录可导出为 JSON；用户案例以本地加载模型保障隐私。许可证信息在 README 内部表述不一致（L3 标注 MIT，L59 称按自身许可分发）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载 GGUF、GPTQ、EXL2 格式模型并管理上下文长度
- 角色预设与会话保存/重载机制
- 暴露 OpenAI 兼容 API 供程序化调用
- 支持 LoRA 微调模型与聊天记录 JSON 导出

## 适用场景

- 在 Windows 桌面本地运行 GGUF 模型起草和润色文档
- 基于本地模型回答客户问题以满足隐私要求
- 通过 OpenAI 兼容 API 对工单做批量摘要
- 为不同客户维护独立的角色预设与系统提示

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L1: Text Generation Webui - Local LLM Chat Interface on Windows 10/11
> L5:  Text Generation Webui - local LLM, GGUF models, character chat, OpenAI API
> L39: I export the conversation as JSON from the Chat tab, then paste the useful parts into my own doc. For anything prog

## 星数曲线

```mermaid
xychart-beta
    title "bumorales/text-generation-webui 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 13 --> 475
    line [51, 186, 265, 373, 437, 437]
```

2026-12-24 51 → 2026-12-29 437（+386）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bfb431fb872e` · [字段定义](../../DATASET.md)*
