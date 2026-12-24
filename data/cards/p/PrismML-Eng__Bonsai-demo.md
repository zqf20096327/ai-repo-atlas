# PrismML-Eng/Bonsai-demo

⭐ 3,828 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PrismML-Eng/Bonsai-demo) · [官网](https://prismml.com/) · 组织维护

**在 Mac/CUDA/Vulkan/ROCm/CPU 本地运行 Bonsai 系列小模型的服务器与脚本集**

PrismML 的 Bonsai 模型本地运行演示仓库：通过 setup.sh 拉取 llama.cpp 分支二进制与模型权重（默认 Bonsai 2.5 27B，约 6.4-7.6 GB），启动本地推理服务器（localhost:8080）提供聊天、视觉输入、工具调用与 Open WebUI/代码解释器集成；Apple Silicon 可走 MLX 后端。支持 2B/4B/9B/27B 多尺寸、GGUF/MLX 两种格式、三种量化打包，通过环境变量配置 GPU offload、上下文长度、思考模式等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bonsai 2.5 GGUF 内置 MTP draft head，服务器默认启用投机解码
- 支持视觉输入（图片/截图/PDF）、原生 tool_calls 与 MCP 服务器
- 2B/4B/9B/27B 多尺寸，GGUF 与 MLX 2-bit 格式
- 环境变量驱动的启动器：GPU offload、上下文、4-bit KV 缓存等可配

## 适用场景

- 在没有云服务的 Mac/PC 上本地跑一个 27B 级 agentic 模型
- 用本地服务器给 Open WebUI 或自写客户端提供 OpenAI 风格 API
- 在 Apple Silicon 上通过 MLX 后端跑 Bonsai 2 的文本/图像/工具调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: Run **Bonsai 2.5 27B**, and the **Bonsai 2** family (2B, 4B, 9B, 27B), locally on Mac (Metal),
> L73: Quick Start below gets you there in two commands: `./setup.sh` downloads Bonsai 2.5 27B, then
> L144: `setup.sh` fetches the llama.cpp binaries for your machine and the Bonsai 2.5 27B

## 星数曲线

```mermaid
xychart-beta
    title "PrismML-Eng/Bonsai-demo 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3514 --> 3856
    line [3542, 3590, 3622, 3626, 3631, 3643, 3657, 3691, 3717, 3728, 3744, 3758, 3771, 3784, 3789, 3791, 3795, 3796, 3800, 3805, 3818, 3819, 3822, 3828, 3828]
```

2026-11-25 3,542 → 2026-12-24 3,828（+286）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `065a7387dae0` · [字段定义](../../DATASET.md)*
