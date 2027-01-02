# BareNative/LocalMind

⭐ 4 · C++ · EUPL-1.2 · 推送 2027-01-01 · [GitHub](https://github.com/BareNative/LocalMind) · 个人维护

**在任意硬件上本地运行 Mistral 5 的 C++23 推理引擎**

C++23 编写的本地 LLM 推理引擎：通过实测机器的内存、PCIe 与 SSD 吞吐量，把 MoE 权重分布到 VRAM、RAM 与 SSD 三层存储上，主目标是 Mistral 5 Nano（95B/激活 6.7B），也支持 Dense Mistral 系列与 GGUF 量化文件。提供 OpenAI 兼容 API（流式、推理分离、函数调用）、Vulkan GPU 引擎及可选 HIP/CUDA/Metal/D3D12 后端，附带实时展示硬件、权重分布与请求过程的界面。提供 Linux/macOS/Windows 测试二进制，或需 CMake≥3.31 与支持 modules 的 C++23 编译器从源码构建；界面当前为法语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层存储放置：MoE 专家权重按实测吞吐分布在 VRAM/RAM/SSD
- OpenAI 兼容 HTTP API，支持流式、独立推理输出与函数调用
- Vulkan 为默认 GPU 后端，另有 HIP/CUDA/Metal/D3D12 可选构建
- 支持 Mistral 5 Nano 图像输入与多 token 预测（可开关）

## 适用场景

- 显存装不下大模型时在本地机器上分层运行 MoE 权重
- 本地搭建 OpenAI 兼容 API 服务并保持数据不出机
- 在 CPU-only 或小显存设备上运行 95B MoE 模型
- 查看模型各部分在硬件上的放置与请求执行时间线

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: LocalMind is an open-source engine and interface for **local LLM inference** whose goal is to **run on any hardware
> L30: - **Drop-in API**: OpenAI-compatible, with streaming, separate reasoning and function calling.
> L66: |OpenAI-compatible HTTP API (streaming, separate reasoning, function calling)|works locally; tested with OpenAI's P

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/LocalMind 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-28 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b767cf0d4508` · [字段定义](../../DATASET.md)*
