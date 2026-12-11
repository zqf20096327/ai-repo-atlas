# PrismML-Eng/Bonsai-demo

⭐ 3,784 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/PrismML-Eng/Bonsai-demo) · [官网](https://prismml.com/) · 组织维护

**本地运行 Bonsai 系列量化模型的 Mac/Linux/Windows 启动脚本集**

通过 setup.sh 与一组启动脚本，在本地下载并运行 Bonsai 2.5 27B 及 Bonsai 2 系列（2B/4B/9B/27B）GGUF/MLX 模型，提供 llama.cpp 服务器、MLX 后端两种路径，覆盖聊天、视觉输入、原生 tool_calls 与 262K 上下文；可选安装 Open WebUI 与代码解释器。默认从 PrismML fork 拉取二进制，Q2_0 格式亦可在官方 llama.cpp b11556+ 运行。面向想在本地机器上跑该模型系列的用户。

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

- Bonsai 2.5 27B 默认模型，GGUF 内置 MTP draft head（CUDA/Metal 默认启用投机解码）
- GGUF 与 MLX 2-bit 双格式，覆盖 2B/4B/9B/27B 四个规格
- 支持视觉输入、原生 OpenAI 风格 tool_calls、MCP 服务器与思维模式
- 脚本自动安装系统依赖、uv、Python venv 并从 Hugging Face 下载权重

## 适用场景

- 在自己 Mac/显卡上本地跑 Bonsai 系列量化模型
- 本地测试带视觉与工具调用的 agent 场景
- 用小显存配置选择 2B/4B/9B 更轻量的模型规格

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
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3485 --> 3811
    line [3512, 3513, 3516, 3523, 3526, 3529, 3532, 3536, 3539, 3543, 3542, 3590, 3622, 3626, 3631, 3643, 3657, 3691, 3717, 3728, 3744, 3758, 3771, 3784, 3784]
```

2026-11-12 3,512 → 2026-12-11 3,784（+272）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7c4fa461a134` · [字段定义](../../DATASET.md)*
