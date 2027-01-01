# joaosump/luma

⭐ 4 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/joaosump/luma) · [官网](https://huggingface.co/joaosump) · 个人维护

**单卡工作站运行超大 MoE 模型的 Rust/CUDA 推理引擎与 API 服务**

以 Rust 与 CUDA 实现的推理引擎和 API 服务器，在单张 NVIDIA GPU、大容量系统内存与 NVMe 存储上运行大型混合专家（MoE）语言模型：按使用频率把专家分层放置于显存、锁页 RAM 区（SIMD CPU 内核执行）或 NVMe。通过 OpenAI 与 Anthropic 兼容 API 提供服务，内置监控仪表盘、指标 JSON API 与对话测试页。要求 Linux x86-64、CUDA 13、≥24GB 显存与 1.85+ Rust，从源码编译构建；每进程仅服务一个模型，仅支持 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 三级专家分层卸载：显存热专家、锁页 RAM（CPU 内核）、NVMe 按需读取，可加第二块 GPU
- OpenAI 与 Anthropic 兼容 API，支持 Chat Completions、Messages 与 Responses 端点
- 面向 agent 场景：跨轮 prompt 缓存、会话驻留、工具调用、图像输入、无损投机解码
- 多种量化权重格式（ggml IQ/K-quants、T16、EXL3），可逐专家混合

## 适用场景

- 在单张 24GB 显卡的工作站上本地运行 DeepSeek/Qwen 级别的大模型
- 用 OpenAI 客户端接入本地推理服务搭建 agent 应用
- 通过仪表盘与指标 API 观察专家放置与解码命中情况

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  A Rust and CUDA inference engine and API server with tiered expert offloading.
> L20: Luma runs very large mixture-of-experts (MoE) language models on a single workstation: one NVIDIA GPU, a large
> L23: through OpenAI- and Anthropic-compatible APIs with a built-in monitoring dashboard.

## 星数曲线

```mermaid
xychart-beta
    title "joaosump/luma 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-28 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3dc36dc34f0e` · [字段定义](../../DATASET.md)*
