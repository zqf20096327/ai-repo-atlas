# tsaipifong/whirl-llm

⭐ 45 · C++ · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/tsaipifong/whirl-llm) · 个人维护 · 中文 README

**面向 AMD RDNA GPU 的 Windows 原生 LLM 推理引擎**

WHIRL 是一个开源（Apache-2.0）的 Windows 平台 LLM 推理引擎，使用 C++/HIP 编写，针对 AMD Ryzen AI Max+ 395 的 Radeon 8060S 与 Radeon AI PRO R9700 GPU。内核全部自带，无需 WSL、Docker 或 ROCm 安装，解压即可运行，仅需 AMD 驱动。内置两个 MXFP4 模型支持（dense 与 MoE），提供 CLI 聊天与 OpenAI 兼容 API 服务器，支持多 GPU 选择、内核调优缓存与投机解码。README 主体为与 llama.cpp ROCm/Vulkan 构建的基准测试数据表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解压即用，仅需 AMD 驱动，无 WSL/Docker/ROCm 安装
- 服务器暴露 OpenAI 兼容 API（/v1/chat/completions 等）
- 支持 --precise 无损输出与 --fast 最高速度模式
- 首次运行自动调优内核并缓存到 %LOCALAPPDATA%

## 适用场景

- 在 Ryzen AI Max+ 395 或 R9700 上本地运行 GGUF 模型
- 为 OpenAI 兼容客户端提供本地推理后端
- 修改与调优 HIP 内核的自定义推理构建

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: WHIRL is an open-source (Apache-2.0) LLM inference engine for AMD GPUs on Windows: native C++/HIP, every kernel inc
> L28: The server speaks the OpenAI API at `http://127.0.0.1:8080/v1` (`/v1/chat/completions`, `/v1/completions`, `/v1/mod

## 星数曲线

```mermaid
xychart-beta
    title "tsaipifong/whirl-llm 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-01"]
    y-axis "stars" 33 --> 46
    line [35, 36, 34, 39, 40, 41, 42, 43, 44, 45, 45]
```

2026-10-29 35 → 2026-12-01 45（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ad4bdc0d2277` · [字段定义](../../DATASET.md)*
