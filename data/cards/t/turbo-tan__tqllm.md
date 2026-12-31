# turbo-tan/tqllm

⭐ 236 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/turbo-tan/tqllm) · [官网](https://tqllm.com) · 个人维护 · 中文 README

**在自有 GPU 上本地运行大模型的 C++ 推理引擎**

单一 C++ 程序的 LLM 推理引擎，支持 NVIDIA CUDA、Apple Silicon Metal、AMD Vulkan 及纯 CPU 运行。自带多种权重格式（TQ 系列、FITQ、EXL3），支持 MoE 专家驻留系统内存、多 GPU 拆分、精确投机解码与 QSA 稀疏长上下文。对外提供 OpenAI 兼容 API、内置聊天页与监控页。安装途径含 macOS 脚本/brew、Linux pip、Docker 镜像、Windows 原生构建与源码编译；MoE 模型暂不支持 Windows 原生。README 提供各显存档位的推荐配置与性能基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份程序覆盖 CUDA/Metal/Vulkan/CPU 四类后端
- 自带 TQ/FITQ 权重格式与精确投机解码（DFlash2/MTP）
- MoE 模型可将专家存入系统 RAM，支持多 GPU 层拆分
- 提供 OpenAI 兼容 API（/v1）与内置聊天页

## 适用场景

- 在消费级显卡上本地部署并服务开源大模型
- 通过 OpenAI 兼容接口接入本地模型到已有应用
- 在 Mac（Apple Silicon）上跑量化大模型
- 双卡加系统内存运行超大 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L40: tqLLM runs large open models on the hardware you already have: one C++ program for NVIDIA (CUDA), Apple Silicon
> L41: (Metal) and older AMD cards (Vulkan); small dense models also run on the CPU alone. It serves an OpenAI-compatible 

## 星数曲线

```mermaid
xychart-beta
    title "turbo-tan/tqllm 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 213 --> 238
    line [215, 217, 219, 220, 224, 225, 226, 227, 229, 233, 236]
```

2026-12-18 215 → 2026-12-31 236（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `acbf125a3b45` · [字段定义](../../DATASET.md)*
