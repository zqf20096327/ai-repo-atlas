# zach0028/oxil

⭐ 394 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/zach0028/oxil) · [官网](https://oxil.dev) · 个人维护

**Apple Silicon 本地 LLM 推理引擎：Mac 离线跑编码 Agent**

用 Rust 与 Direct Metal 4 编写的本地 LLM 推理引擎，读取 MLX safetensors、OXIL FITQ、FP8 与零拷贝 GGUF v3 格式模型，在 M1–M6 芯片的 Mac 上离线运行。针对长上下文编码 Agent 场景提供 HotSession 会话池、SSD 分层恢复、连续批处理与 MTP 投机解码，另含基于 Apple Neural Engine 的本地语音听写（oxil voice）与 notch 遥测 HUD。README 提供基准数据表，通过 brew 或源码安装，无安装包之外的运行时依赖声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 MLX、FITQ、FP8、GGUF v3 多种模型格式与 19 种 GGML 量化类型
- HotSession 会话池支持 500K–1M 上下文的快速恢复与多 Agent 批处理
- oxil voice 在 Apple Neural Engine 上做 14 语言本地听写
- 提供 oxil bench --eval 提交社区基准到在线排行榜

## 适用场景

- 在 64 GB MacBook 上本地运行长上下文编码 Agent（如 Claude Code）
- 离线环境部署本地 LLM 推理服务
- 在 16–48 GB 内存 Mac 上运行量化大模型
- Mac 本地语音听写转写

## 场景标签

`推理引擎` `模型量化` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L1: OXIL — Low-level LLM engine pushing Apple Silicon to its limits.
> L31: **OXIL** addresses all three natively on Apple Silicon: **`114-189 tok/s`** lossless Qwen4 coding & batched decode,
> L33: > **Current scope (`v0.3.13` — Universal HotSession + Qwen4 HYPREX Async Overlap + Inkling 2 Direct Metal + Oh My P

## 星数曲线

```mermaid
xychart-beta
    title "zach0028/oxil 星数(近 18 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 432
    line [14, 52, 57, 66, 73, 86, 127, 159, 172, 193, 275, 301, 320, 340, 366, 382, 394, 394]
```

2026-12-14 14 → 2027-01-02 394（+380）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bac403d19a47` · [字段定义](../../DATASET.md)*
