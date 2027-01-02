# tuff-app/TUFF

⭐ 88 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tuff-app/TUFF) · [官网](https://tuff-app.github.io/) · 个人维护

**Mac 本地 LLM 应用：SSD 流式运行超内存 MoE 模型**

面向 Apple Silicon Mac 的本地大模型应用，SwiftUI 界面搭配自研 Swift/Metal 推理引擎（非 MLX/llama.cpp）。核心机制是把 MoE 模型的专家权重留在 SSD，按 token 读取所需专家，从而在内存不足时运行超大模型。功能含聊天（推理/图片/文件附件）、网页与文件夹检索引用、模型基准测试、本地 OpenAI 兼容后台 API 服务器及 tuff 命令行工具。需 macOS 15+ 的 Apple Silicon Mac；安装包未公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSD 流式读取 MoE 专家，16GB 内存可运行 111GB 模型
- 内置本地 OpenAI 兼容服务器（Background API）供 agent 等应用调用
- 可接入 OpenAI/Anthropic/OpenRouter/Ollama/LM Studio 外部提供方，密钥存于 Keychain
- 模型基准测试并可分享到排行榜，含 tuff 命令行工具

## 适用场景

- 在内存有限的 MacBook 上本地运行超大开源模型
- 为本地 agent/编码工具提供 OpenAI 兼容的本地 API
- 完全离线聊天，数据不出本机
- 在真实 Mac 上测各模型速度并分享结果

## 场景标签

`推理引擎` `模型评测` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L60: - **Background API.** A local OpenAI-compatible server for agents and other
> L166: |Own engine, not MLX or llama.cpp|✅|❌|❌|✅|✅|
> L170: |Models|18|GGUF / MLX catalog|Model library|13 engines, mostly MoE|Gemma 26B|

## 星数曲线

```mermaid
xychart-beta
    title "tuff-app/TUFF 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 80 --> 90
    line [81, 83, 84, 85, 86, 87, 88, 89, 88, 88]
```

2026-12-04 81 → 2027-01-02 88（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `36aa0def0783` · [字段定义](../../DATASET.md)*
