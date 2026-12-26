# turbo-tan/tqllm

⭐ 227 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/turbo-tan/tqllm) · [官网](https://tqllm.com) · 个人维护

**本地 GPU 上的 C++ LLM 推理引擎：多硬件运行开源大模型**

用单个 C++ 程序在自有硬件上运行开源大模型：覆盖 NVIDIA CUDA、Apple Silicon Metal 与 AMD Vulkan，小模型可在纯 CPU 运行；以自有量化权重格式与推测解码让大模型适配消费级显卡，MoE 专家可放系统内存。提供 OpenAI 兼容 API、聊天页面与监控界面。通过安装脚本/brew/pip/Docker/源码分发，README 给出各显存档位的推荐配置与基准测试数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套程序覆盖 CUDA/Metal/Vulkan，小模型可纯 CPU 运行
- 提供 OpenAI 兼容 API 与内置聊天页面（localhost:8086）
- 自有量化格式（TQ/TQX/FITQ/EXL3）与 DFlash2、MTP 推测解码
- MoE 专家权重放系统 RAM/NVMe，多 GPU 分层切分长上下文

## 适用场景

- 在消费级显卡上本地运行开源大模型并对外提供 API
- 在 Apple Silicon 上离线跑大模型聊天
- 小显存显卡通过专家卸载运行大型 MoE 模型
- 长上下文文档处理（最高 256K+ token 提示）

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L40: tqLLM runs large open models on the hardware you already have: one C++ program for NVIDIA (CUDA), Apple Silicon
> L41: (Metal) and older AMD cards (Vulkan); small dense models also run on the CPU alone. It serves an OpenAI-compatible 
> L87: Then open localhost:8086 to chat, or point your app at `http://localhost:8086/v1`:

## 星数曲线

```mermaid
xychart-beta
    title "turbo-tan/tqllm 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 214 --> 228
    line [215, 217, 219, 220, 224, 225, 226, 227, 227]
```

2026-12-18 215 → 2026-12-26 227（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `88bd21321e84` · [字段定义](../../DATASET.md)*
