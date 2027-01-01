# Atlas-Inf/atlas

⭐ 57 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Atlas-Inf/atlas) · [官网](https://atlasinference.dev) · 个人维护

**在本地 NVIDIA/AMD 硬件上统一运行 LLM 的纯 Rust 推理引擎**

Atlas 是一个开源（AGPLv3）的纯 Rust 本地 LLM 推理引擎，以单个约 75 MB 二进制分发，无 Python、无 PyTorch 依赖。同一引擎与内核代码统一覆盖 NVIDIA DGX Spark/GB10 与 AMD Strix Halo/gfx1151，启动时按 config.json 自动选择针对硬件与模型组合预编译的内核。提供 OpenAI、Anthropic 与 Responses 三种 API 于同一端口，支持流式、视觉、工具调用与推理轨迹；模型通过 HuggingFace ID 或 sparkrun recipe 启动，另提供 Linux/Windows 源码构建路径与实验性 Apple Silicon 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制（~75 MB）、零 Python/PyTorch 依赖，一条命令启动服务
- 统一引擎覆盖 NVIDIA GB10 与 AMD Strix Halo，含预编译内核
- 同一端口提供 OpenAI/Anthropic/Responses API，支持流式、视觉与工具调用
- 按硬件与模型组合提供定制内核，支持 sparkrun recipe 启动

## 适用场景

- 在 DGX Spark 或 Strix Halo 桌面硬件上本地运行大模型
- 用兼容 OpenAI/Anthropic 的本地 API 替代云端调用
- 在 64/128 GB 统一内存主机上部署 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6:  Pure Rust inference. Zero dependencies. One command.
> L26: Atlas is an open source, pure Rust local AI inference engine built to run uniformly across NVIDIA (DGX Spark / GB10
> L31: - **Drop-In Local API**: OpenAI, Anthropic, and Responses APIs on the same port with streaming, vision, tool callin

## 星数曲线

```mermaid
xychart-beta
    title "Atlas-Inf/atlas 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 47 --> 58
    line [48, 51, 52, 53, 54, 55, 56, 57, 57]
```

2026-12-03 48 → 2027-01-01 57（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c74fa594ee51` · [字段定义](../../DATASET.md)*
