# surya-koritala/Glyd

⭐ 186 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**为开发者提供本地/多 GPU 运行开源 LLM 的 Rust 推理引擎**

以 Rust 编写、自带 CUDA kernel 的开源 LLM 推理引擎：对模型权重做无损或有损压缩（5 个级别，含 MoE 专家层 2-3 bit 方案），按本机 GPU/RAM/磁盘规划模型分布后运行。提供 OpenAI、Anthropic、Ollama 兼容 API，支持多模型常驻后台服务、多 GPU 切分与跨机集群（实验性），并保留起源的对象存储文件压缩功能。安装脚本覆盖 Linux/Windows，macOS 与 CPU 后端处于 preview/参考实现状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 5 级压缩：无损 penguin 至 MoE 专家 2-3 bit 的 hummingbird
- 按硬件自动规划：glyd fit 生成模型到 GPU/RAM/NVMe 的放置方案
- OpenAI/Anthropic/Ollama 兼容 API 与后台多模型服务
- 跨多 GPU 切分与 glyd cluster 跨机运行（实验性）

## 适用场景

- 在本地 GPU 上用 CLI 直接运行开源 LLM 对话
- 为 agent 工具（如 Open WebUI、aider）提供本地 API 后端
- 在多 GPU 服务器上按显存规划运行大模型
- 对 MoE 模型做专家层低比特压缩以装入有限显存

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs.

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 181 --> 188
    line [186, 187, 186, 187, 186, 185, 184, 183, 182, 183, 182, 183, 186]
```

2026-12-02 186 → 2026-12-31 186（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `dc559c9ab031` · [字段定义](../../DATASET.md)*
