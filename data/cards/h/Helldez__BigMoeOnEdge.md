# Helldez/BigMoeOnEdge

⭐ 1,454 · C++ · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Helldez/BigMoeOnEdge) · 个人维护

**在内存不足的设备上流式运行超大 MoE 模型的推理引擎**

基于 llama.cpp 公共 API 构建的 MoE 模型推理引擎：将常用专家与每 token 权重保留在 VRAM/RAM，其余从闪存按需流式读取，输出与全模型驻留内存一致并提供测试校验。`--auto` 规划器测量机器内存、存储速度与 CPU/GPU/NPU 后自动生成缓存与线程配置。提供桌面/手机应用、CLI 与 OpenAI/Anthropic 兼容本地服务器，支持多级缓存与视觉模型（mmproj）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VRAM→RAM→Flash 三级专家缓存，闪存流式只读
- --auto 规划器按测量结果自动配置，Plan 界面展示决策
- OpenAI 与 Anthropic 兼容服务器，支持流式、工具调用与图像输入
- 覆盖 Android/iOS/macOS/Windows/Linux 与 CPU、Metal、CUDA、HIP、Vulkan、OpenCL、Hexagon NPU 后端

## 适用场景

- 在 12 GB 手机或 16 GB 笔记本上本地运行 35B 级以上 MoE 模型
- 为 opencode、Claude Code、Codex CLI 等编码 agent 提供本地大上下文模型服务
- 无独立 GPU 的 CPU-only 环境下运行超大 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L43: - **Apps and a server.** A desktop app, phone apps, and an OpenAI- and Anthropic-compatible server
> L182: The engine uses llama.cpp's public API, so its quantizations, tokenizers and chat templates work

## 星数曲线

```mermaid
xychart-beta
    title "Helldez/BigMoeOnEdge 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 661 --> 1498
    line [730, 740, 744, 785, 839, 850, 862, 970, 1010, 1030, 1040, 1056, 1071, 1085, 1100, 1128, 1170, 1200, 1217, 1253, 1276, 1296, 1326, 1364, 1402, 1429, 1429]
```

2026-11-08 730 → 2026-12-08 1,429（+699）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9ff04130e117` · [字段定义](../../DATASET.md)*
