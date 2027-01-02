# Yamz-Labs/kyojin

⭐ 254 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Yamz-Labs/kyojin) · [官网](https://yamzlabs.com) · 组织维护 · 中文 README

**本地运行大模型推理服务器，提供 OpenAI/Anthropic 兼容 API**

面向 Apple Silicon、NVIDIA 与 AMD Strix Halo 硬件的本地 LLM 推理引擎与服务器，MIT 许可。安装脚本自动检测硬件并下载匹配模型，启动后提供 OpenAI（chat/completions、responses）与 Anthropic（messages）格式的 HTTP API，可一键接入 Claude Code、Codex 等编码代理。支持 Vision、流式工具调用、结构化 JSON、连续批处理与投机解码，以及跨重启的持久前缀缓存。模型以 EXL3、GGUF、NVFP4、MXFP4、FP8 权重加载，通过 Metal/CUDA/ROCm 内核运行；无原生 Windows 支持，V2 单卡单模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 与 Anthropic API 端点，一键接入 Claude Code/Codex/OpenCode/Hermes
- 跨 Apple Silicon、NVIDIA CUDA、AMD ROCm 三类硬件的统一引擎
- 支持 EXL3/GGUF/NVFP4/MXFP4/FP8 权重直接加载
- 连续批处理+投机解码、持久前缀缓存、Prometheus 指标

## 适用场景

- 在自己的 Mac 或 GPU 机器上跑大模型供本地应用调用
- 为 Claude Code 等编码代理配置本地模型后端
- 单机多用户并发推理并监控吞吐指标

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10:  Native local inference for Apple Silicon, NVIDIA and AMD Strix Halo — OpenAI and Anthropic APIs for chat, tools an
> L136: - **One-command agent setup.** Claude Code, Codex, OpenCode and Hermes connect directly through `/v1/messages`, `/
> L145: Kyojin (巨人, *giant*) represents every model as a graph of blocks over one shared server, scheduler, cache and draf

## 星数曲线

```mermaid
xychart-beta
    title "Yamz-Labs/kyojin 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 248 --> 255
    line [251, 252, 250, 249, 250, 251, 252, 251, 252, 254, 253, 254, 253, 254, 254]
```

2026-12-04 251 → 2027-01-02 254（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `09aee83d152f` · [字段定义](../../DATASET.md)*
