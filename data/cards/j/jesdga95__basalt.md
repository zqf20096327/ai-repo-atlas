# jesdga95/basalt

⭐ 11,423 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jesdga95/basalt) · [官网](https://basaltllm.com) · 个人维护

**面向 NVIDIA Blackwell GPU 的本地 LLM 推理引擎**

本地大模型推理引擎，支持 Qwen4-35B-A3B、DeepSeek-V4.1-Flash 等 13 个模型，运行于 NVIDIA Blackwell GPU（sm_120/sm_121，含 DGX Spark 与 RTX Spark）。MoE 模型专家权重放不进显存时可驻留系统内存，支持多 GPU。服务器暴露 OpenAI 与 Anthropic 兼容 API，附带 Web 聊天控制台、文档/PDF 读取、图像与视频输入（需 FFmpeg）。提供预编译发行包、Docker 镜像与源码构建三种安装方式，`basalt doctor` 可检查驱动与库环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 Blackwell GPU（sm_120/sm_121）本地运行，MoE 专家权重可放入系统内存
- 服务器提供 OpenAI 与 Anthropic 兼容 API 及 Web 控制台
- 支持文档（PDF/文本）、图像与视频输入，多数模型默认启用 drafter
- 提供 release/Docker/源码三种安装方式与 doctor 环境检查工具

## 适用场景

- 在 Blackwell GPU 工作站或 DGX Spark 上本地运行大模型
- 通过 OpenAI 兼容 API 为本地应用提供推理服务
- 在显存不足时借助系统内存运行 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Basalt is a local inference engine for large language models: **Qwen3.8-Flash-Next**, **DeepSeek-V4.1-Flash**, **Qwe
> L22: - Linux x86-64 with AVX2, or Windows 10 1903+ x64, with an NVIDIA Blackwell GPU (compute capability 12.0) (platform
> L6: (the experts of a mixture-of-experts model) in system RAM, and optionally on more GPUs. The server speaks the OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "jesdga95/basalt 星数(近 12 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8277 --> 11709
    line [8563, 8843, 9155, 9391, 9595, 9784, 9988, 10198, 10439, 11209, 11423, 11423]
```

2026-12-20 8,563 → 2027-01-02 11,423（+2,860）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4e14deda4285` · [字段定义](../../DATASET.md)*
