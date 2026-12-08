# PrismML-Eng/Bonsai-demo

⭐ 3,771 · Shell · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PrismML-Eng/Bonsai-demo) · [官网](https://prismml.com/) · 组织维护

**本地运行 Bonsai 系列小模型的一键式演示包**

由 PrismML 提供的 Bonsai 模型演示仓库：通过 setup.sh 脚本下载模型权重与 llama.cpp fork 二进制，在 macOS/Linux/Windows 上启动本地聊天、视觉与工具调用服务器（localhost:8080），并可选安装 Open WebUI 与代码解释器。支持 GGUF 与 MLX 两种格式、2B 到 27B 四个尺寸，带思考模式采样参数、MTP 投机解码与 262K 上下文。苹果硅平台另有 MLX 启动脚本。权重从 Hugging Face 公开下载，无需 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- setup.sh 两条命令完成下载与启动 llama.cpp 本地服务器
- GGUF 与 MLX 2-bit 双格式，2B/4B/9B/27B 多尺寸可选
- 原生 OpenAI 风格 tool_calls、MCP 服务器与图像/PDF 输入
- 内置 MTP draft head 的投机解码，CUDA/Metal 默认开启

## 适用场景

- 在 Mac 或 GPU 机器上本地跑 27B 量化模型做对话
- 测试小尺寸模型（2B/4B/9B）在本地设备的推理表现
- 搭建带工具调用和视觉输入的本地 OpenAI 风格 API

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L16: Run **Bonsai 2.5 27B**, and the **Bonsai 2** family (2B, 4B, 9B, 27B), locally on Mac (Metal),
> L73: Quick Start below gets you there in two commands: `./setup.sh` downloads Bonsai 2.5 27B, then
> L144: `setup.sh` fetches the llama.cpp binaries for your machine and the Bonsai 2.5 27B

## 星数曲线

```mermaid
xychart-beta
    title "PrismML-Eng/Bonsai-demo 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3470 --> 3784
    line [3496, 3502, 3507, 3512, 3513, 3516, 3523, 3526, 3529, 3532, 3536, 3539, 3543, 3542, 3590, 3622, 3626, 3631, 3643, 3657, 3691, 3717, 3728, 3744, 3758, 3758]
```

2026-11-08 3,496 → 2026-12-08 3,758（+262）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f27bc13c508d` · [字段定义](../../DATASET.md)*
