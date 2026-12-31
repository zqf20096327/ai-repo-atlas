# erfanzar/inferrax

⭐ 1,133 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/erfanzar/inferrax) · 个人维护

**Apple Silicon 上的 Rust+Metal LLM 推理与 OpenAI/Anthropic 服务引擎**

以 Rust 编写的原生 Metal 推理与服务引擎，读取 MLX SafeTensors、预打包 .rax 检查点与 Hugging Face 仓库，无需 Python 或 MLX 运行时。提供 OpenAI 与 Anthropic 兼容 API 端点、投机解码（DFlash2/DSpark/MTP）、SSD 持久化前缀 KV 缓存、MoE 有限驻留调度与量化（NVFP4/INT8 等）。仅支持 Apple Silicon macOS，推理专用；构建通过 cargo，基准数据在 M5 Max 上测得，M1–M4 覆盖仍在硬件验证中。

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

- 提供 OpenAI 与 Anthropic 兼容 API 端点（/v1/messages、/v1/chat/completions 等）
- SSD 持久化前缀 KV 缓存，跨会话/重启惰性恢复且位精确
- 投机解码（DFlash2/DSpark/MTP）随 .rax 检查点自动挂载
- 纯 Rust TLS Hugging Face Hub 客户端（断点续传、--offline、push）

## 适用场景

- 在 Mac 上本地部署大模型并给 OpenAI/Anthropic 客户端供服务
- 内存受限设备上运行大型 MoE 模型
- 需要跨重启复用长提示词缓存的多轮服务场景

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Rust and native Metal inference engine and OpenAI/Anthropic server for Apple Silicon. Reads MLX SafeTensors, pre-pac
> L45: - **Agent harnesses & endpoints**: OpenAI (`/v1/chat/completions`, `/v1/responses`, `/v1/completions`), Anthropic (

## 星数曲线

```mermaid
xychart-beta
    title "erfanzar/inferrax 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 185 --> 1219
    line [271, 645, 789, 839, 938, 1100, 1133]
```

2026-12-24 271 → 2026-12-31 1,133（+862）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b87f7bd284fd` · [字段定义](../../DATASET.md)*
