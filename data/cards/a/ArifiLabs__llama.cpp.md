# ArifiLabs/llama.cpp

⭐ 14 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/ArifiLabs/llama.cpp) · [官网](https://arifilabs.com/llama-cpp/) · 组织维护

**面向 iGPU 小主机/笔记本的本地 LLM 推理引擎**

llama.cpp 的便携 Vulkan 发行版，面向无独立显卡的消费级迷你主机与笔记本 iGPU（Windows/Linux），在 AMD Radeon 890M/780M 上端到端验证，覆盖 12 个模型家族 3B 至 763B，上下文从 2K 到约 1M token，附 WikiText-2 PPL/KLD 质量检查与长上下文召回测试。提供 llama-server 的 OpenAI 兼容服务、投机解码（7 种 drafter 统一控制器）、多种量化格式 Vulkan shader，以及配套的 llama-voice.cpp 语音内核。发布物为自包含 ZIP/tar.gz，零环境变量配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 CUDA/ROCm/独立显卡，Vulkan 运行于消费级 iGPU
- llama-server 提供 OpenAI 兼容接口，2 条命令即可运行
- 7 种投机解码 drafter 统一 MoE 感知控制器
- 配套 llama-voice.cpp 共享 Vulkan TTS 内核

## 适用场景

- 在没有独显的迷你主机/笔记本上本地运行大模型
- iGPU 上跑 128K 到约 1M 的长上下文推理
- 本地启动 OpenAI 兼容服务接入应用

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L16: **ArifiLabs `llama.cpp`** is a portable Vulkan build of `llama.cpp` engineered for **consumer mini-PCs and laptops 
> L36: 2. Start the OpenAI-compatible server on your built-in iGPU:

## 星数曲线

```mermaid
xychart-beta
    title "ArifiLabs/llama.cpp 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 15
    line [11, 12, 14, 14]
```

2026-12-21 11 → 2026-12-31 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `911f85d768ac` · [字段定义](../../DATASET.md)*
