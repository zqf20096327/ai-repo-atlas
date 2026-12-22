# Zyora-Dev/zse

⭐ 242 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/Zyora-Dev/zse) · [官网](https://zyoralabs.com) · 个人维护

**零依赖 Rust LLM 推理引擎，编译 checkpoint 后运行**

ZSE 是一个无第三方依赖的 Rust LLM 推理引擎：把 HuggingFace checkpoint 提前编译为单个映射的 .zeru 工件（含操作带、张量表与量化权重），运行时直接映射执行，无 Python 启动开销。后端为手写绑定的 CUDA 驱动 API 与 Metal，量化为 4-bit MLX 风格仿射量化，支持 paged attention、continuous batching、多 GPU 与超内存模型。服务端提供 OpenAI 兼容 HTTP API。需自行源码编译，CUDA 路径需 NVIDIA 驱动与 CUDA toolkit，Metal 路径需 Apple Silicon；ROCm 不支持。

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

- 零第三方依赖，tokenizer/量化器/kernel/HTTP 服务器均在仓库内实现
- checkpoint 一次性编译为 .zeru 工件，运行时映射执行
- CUDA 与 Metal 双后端，支持 paged attention、continuous batching、多 GPU
- serving 提供 OpenAI 兼容 API，现有客户端可直接使用

## 适用场景

- 在 NVIDIA GPU 或 Apple Silicon 上本地编译并运行开源 LLM
- 通过 OpenAI 兼容接口把本地模型接入现有客户端
- 运行超过内存容量的模型（专家缓存）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **An LLM inference engine with no third-party dependencies.**
> L12: ZSE compiles a HuggingFace checkpoint into a single mapped artifact and
> L54: |`zeru serve <name>`|serve it, OpenAI-compatible|
> L99: A checkpoint is compiled once, ahead of time, into a `.zeru` artifact: a

## 星数曲线

```mermaid
xychart-beta
    title "Zyora-Dev/zse 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-06", "2026-12-22"]
    y-axis "stars" 240 --> 243
    line [242, 241, 242, 242]
```

2026-11-23 242 → 2026-12-22 242（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b6ba639740b2` · [字段定义](../../DATASET.md)*
