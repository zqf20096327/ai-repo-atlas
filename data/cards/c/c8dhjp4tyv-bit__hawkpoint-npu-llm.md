# c8dhjp4tyv-bit/hawkpoint-npu-llm

⭐ 34 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/c8dhjp4tyv-bit/hawkpoint-npu-llm) · 个人维护

**在 AMD XDNA1 NPU 上运行小型 LLM 的推理运行时**

面向 Phoenix/Hawk Point Ryzen AI 处理器的实验性研究项目：提供三条独立运行路径——原生 MLIR-AIE/IRON 运行时、Ollama XDNA1 补丁、Colibri C/XDNA 后端，将 SmolLM 135M 与 Qwen2.5 0.5B 检查点编译到 AIE2 阵列执行，CPU 负责分词与编排。附带 OpenAI 兼容 API 服务器、终端聊天、Open WebUI 启动器、Prometheus 指标与 Dockerfile/Compose。仅支持四个匹配硬件图的检查点，非 AMD 官方项目，alpha 标签不代表可用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三条独立 XDNA1 运行路径：原生 MLIR-AIE、Ollama 补丁、Colibri 后端
- OpenAI 兼容 /v1/chat/completions 与 /v1/completions 端点，支持流式输出
- 可配置 NPU/CPU 层卸载的混合执行与前缀缓存
- 仅接受 hidden size/层数/词表等匹配已实现硬件图的检查点

## 适用场景

- 在 Ryzen AI NPU 上本地推理 SmolLM/Qwen 小模型
- 通过 Ollama 补丁让现有 Qwen 模型调度 NPU
- 为 Open WebUI 提供 OpenAI 兼容的本地 NPU 后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: This repository now contains three independent XDNA1 paths:
> L30: |Native MLIR-AIE runtime below|Small supported checkpoints with a custom OpenAI-compatible server|
> L158: - OpenAI-compatible `POST /v1/chat/completions` and `POST /v1/completions`

## 星数曲线

```mermaid
xychart-beta
    title "c8dhjp4tyv-bit/hawkpoint-npu-llm 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-29", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 32, 33, 34, 34]
```

2026-11-18 31 → 2026-12-17 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `06ed003726cc` · [字段定义](../../DATASET.md)*
