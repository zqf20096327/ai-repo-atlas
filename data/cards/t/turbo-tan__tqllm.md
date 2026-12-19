# turbo-tan/tqllm

⭐ 219 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/turbo-tan/tqllm) · [官网](https://tqllm.com) · 个人维护

**在自有 GPU 上本地运行大模型的 C++ 推理引擎与 API 服务**

单一 C++ 程序，覆盖 NVIDIA CUDA、Apple Silicon Metal 与旧 AMD 卡的 Vulkan 后端，内置 OpenAI 兼容 API 服务器、聊天页面与监控页。通过 TurboQuant 权重格式与 MoE 专家溢出到系统 RAM 的方式在小显存卡上运行大模型，支持双卡分层切分、多用户并发与精确投机解码；首轮运行自动下载默认模型 Qwen3.8-27B，用户也可自带 GGUF/EXL3 等权重文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器 + 聊天页 /monitor 监控页内置
- MoE 专家溢出到系统 RAM、TurboQuant 量化权重在小显存卡上运行大模型
- 支持 CUDA/Metal/Vulkan 三种后端与双 GPU `--split layer`
- 内置 embeddings、图像输入，可对接 claude/codex/opencode 编码代理

## 适用场景

- 在没有云端 API 的本地 GPU 上部署大模型推理服务
- 给编码代理配置本地 OpenAI 兼容接口
- 在 16GB 显存或 Apple Silicon 上运行超大参数 MoE 模型
- 多用户共享一台多卡推理服务器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run big open models fast on your own GPU.** One C++ program for NVIDIA (CUDA) and Apple Silicon (Metal): an
> L55: - **Serving:** OpenAI-compatible API, many users at once (`--np`), two GPUs, and one address in front of several ma

## 星数曲线

```mermaid
xychart-beta
    title "turbo-tan/tqllm 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 214 --> 218
    line [215, 217]
```

2026-12-18 215 → 2026-12-19 217（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a87c26cbe6ca` · [字段定义](../../DATASET.md)*
