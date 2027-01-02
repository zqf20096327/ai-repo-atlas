# erfanzar/inferrax

⭐ 1,174 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/erfanzar/inferrax) · 个人维护

**面向 Apple Silicon 的 Rust+Metal 本地 LLM 推理与 OpenAI/Anthropic 服务引擎**

以 Rust 编写、基于 Metal 的推理与服务引擎，读取 MLX SafeTensors、预打包 .rax 检查点与 Hugging Face 仓库，无需 Python、MLX 运行时或 llama.cpp。提供 OpenAI 与 Anthropic 兼容端点、投机解码（DFlash2/DSpark/MTP）、跨重启的 SSD 前缀 KV 缓存、MoE 专家按需驻留调度与终端遥测 HUD，另含原生 macOS 应用。仅支持 Apple Silicon macOS，推理专用，基准测试在 Apple M5 Max 上进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI（/v1/chat/completions 等）与 Anthropic（/v1/messages）服务端点
- 预打包 .rax 检查点捆绑投机 drafter 并附 SHA-256 校验
- 持久化 SSD 前缀 KV 缓存，跨会话/重启加载且位精确
- 原生 macOS 应用支持加载模型、设置参数并显示实时用量图表

## 适用场景

- 在 Mac 上本地运行 DeepSeek/Qwen/Mistral 等模型并提供 API 服务
- 将本地模型接入 claude/codex 等 agent 工具
- 长提示词多轮对话场景下避免重复 prefill

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Rust and native Metal inference engine and OpenAI/Anthropic server for Apple Silicon. Reads MLX SafeTensors, pre-pac
> L45: - **Agent harnesses & endpoints**: OpenAI (`/v1/chat/completions`, `/v1/responses`, `/v1/completions`), Anthropic (

## 星数曲线

```mermaid
xychart-beta
    title "erfanzar/inferrax 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 183 --> 1244
    line [271, 645, 789, 839, 938, 1100, 1133, 1156, 1156]
```

2026-12-24 271 → 2027-01-02 1,156（+885）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `58d542c27e1e` · [字段定义](../../DATASET.md)*
