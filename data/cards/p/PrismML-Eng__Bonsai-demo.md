# PrismML-Eng/Bonsai-demo

⭐ 3,841 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/PrismML-Eng/Bonsai-demo) · [官网](https://prismml.com/) · 组织维护

**在 Mac/Linux/Windows 本地运行 Bonsai 系列小体积模型的演示脚本集**

提供一组安装与启动脚本，本地下载并运行 PrismML 的 Bonsai 2.5 27B 及 Bonsai 2 系列（2B/4B/9B/27B）模型，输出聊天、视觉问答与工具调用能力；默认通过 llama.cpp fork 的预编译二进制在 8080 端口起服务，可选 MLX 后端（Apple Silicon）、Open WebUI 与代码解释器。setup.sh 自动检查系统依赖、创建 Python venv 并下载权重；默认打包为约 1.75 bits/weight 的低比特格式，模型文件也可在官方 llama.cpp b11556+ 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两命令启动：setup.sh 下载模型与二进制，脚本起本地服务（localhost:8080）
- 支持 GGUF 与 MLX 2-bit 两种格式，覆盖 CUDA/Vulkan/ROCm/Metal/CPU 后端
- 原生 OpenAI 风格 tool_calls、MCP 支持、视觉输入与 262K 上下文
- GGUF 内置 MTP draft head，默认启用投机解码

## 适用场景

- 在本地电脑上跑通 Bonsai 模型的聊天与图像问答
- 测试低比特量化模型的工具调用能力
- 为 agent 应用接入本地小模型服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L18: Run **Bonsai 2.5 27B**, and the **Bonsai 2** family (2B, 4B, 9B, 27B), locally on Mac (Metal),
> L26: **Bonsai 2.5 27B is this demo's default**: the agentic release of the Bonsai 27B line, built for
> L76: `./scripts/start_llama_server.sh` gives you chat, vision and tools at http://localhost:8080.

## 星数曲线

```mermaid
xychart-beta
    title "PrismML-Eng/Bonsai-demo 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3624 --> 3860
    line [3643, 3657, 3691, 3717, 3728, 3744, 3758, 3771, 3784, 3789, 3791, 3795, 3796, 3800, 3805, 3818, 3819, 3822, 3828, 3830, 3837, 3838, 3840, 3841]
```

2026-12-01 3,643 → 2026-12-30 3,841（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0d10ca1d1122` · [字段定义](../../DATASET.md)*
