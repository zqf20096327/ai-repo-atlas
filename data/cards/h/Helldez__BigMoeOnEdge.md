# Helldez/BigMoeOnEdge

⭐ 1,253 · C++ · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Helldez/BigMoeOnEdge) · 个人维护

**在手机/笔记本上运行超过内存容量的 MoE 模型的推理引擎**

基于 llama.cpp 公共 API 的 MoE 推理引擎，通过三级缓存（VRAM/RAM/Flash）把超出内存的专家权重从闪存按需流式读取，输出与全量内存加载一致。--auto 由规划器测量机器内存、存储速度与各处理器后自动确定缓存、线程与设备分工。提供桌面应用、Android/iOS 应用、CLI，以及兼容 OpenAI 与 Anthropic API 的本地服务器（流式、工具调用、视觉 mmproj）。覆盖 Android/iOS/macOS/Windows/Linux，后端含 CPU、Metal、CUDA、HIP、Vulkan、OpenCL、Hexagon NPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级缓存（VRAM/RAM/Flash）流式读取超出内存的专家权重，声明无损输出
- --auto 规划器测量机器与模型自动生成运行计划
- 兼容 OpenAI 与 Anthropic API 的本地服务器，支持流式、工具调用与 mmproj 图像输入
- 支持 CPU、Metal、CUDA、HIP、Vulkan、OpenCL 与 Hexagon NPU 后端

## 适用场景

- 在 12GB 手机或 16GB 笔记本上本地运行大参数 MoE 模型
- 给 opencode、Claude Code、Codex CLI 等编码 agent 提供本地大上下文模型服务
- 在无独立显卡的 CPU 机器上运行超过内存的 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Run Mixture-of-Experts models larger than your device's memory. The engine keeps the weights every
> L43: - **Apps and a server.** A desktop app, phone apps, and an OpenAI- and Anthropic-compatible server
> L182: The engine uses llama.cpp's public API, so its quantizations, tokenizers and chat templates work

## 星数曲线

```mermaid
xychart-beta
    title "Helldez/BigMoeOnEdge 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 593 --> 1313
    line [680, 685, 689, 695, 697, 653, 730, 740, 744, 785, 839, 850, 862, 970, 1010, 1030, 1040, 1056, 1071, 1085, 1100, 1128, 1170, 1200, 1217, 1253, 1253]
```

2026-10-29 680 → 2026-12-01 1,253（+573）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dd0f1fed95bd` · [字段定义](../../DATASET.md)*
