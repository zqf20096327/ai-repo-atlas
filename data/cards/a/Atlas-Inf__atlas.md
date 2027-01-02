# Atlas-Inf/atlas

⭐ 57 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Atlas-Inf/atlas) · [官网](https://atlasinference.dev) · 个人维护

**纯 Rust 无依赖本地 LLM 推理引擎，统一支持 NVIDIA/AMD**

Atlas 是一个开源、纯 Rust 编写的本地 AI 推理引擎，目标是让用户在自己的算力上运行 LLM。它以单个约 75 MB 的二进制分发，含预编译内核，无 Python 与 PyTorch 依赖；同一引擎代码覆盖 NVIDIA DGX Spark（GB10）与 AMD Strix Halo，启动时从 config.json 自动选择内核，支持 HuggingFace 模型 ID 直载与 sparkrun recipe 启动，并暴露 OpenAI/Anthropic/Responses 兼容 API。已发布于 MLPerf Inference v6.1。当前支持硬件为 GB10 与 Strix Halo，Apple Silicon 为实验性后端。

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

- 纯 Rust、零依赖、单二进制（约 75 MB）含预编译内核
- 同一引擎统一支持 NVIDIA GB10 与 AMD Strix Halo
- 同端口提供 OpenAI、Anthropic、Responses API，含流式、视觉与工具调用
- 启动时从 config.json 自动选择平台与模型的预设参数

## 适用场景

- 在 DGX Spark 或 Strix Halo 上一条命令本地部署大模型
- 为本地模型提供 OpenAI 兼容 API 供应用接入
- 在无 Python/PyTorch 依赖链的环境中运行推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: Atlas is an open source, pure Rust local AI inference engine built to run uniformly across NVIDIA (DGX Spark / GB10
> L31: - **Drop-In Local API**: OpenAI, Anthropic, and Responses APIs on the same port with streaming, vision, tool callin

## 星数曲线

```mermaid
xychart-beta
    title "Atlas-Inf/atlas 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 47 --> 58
    line [48, 51, 52, 53, 54, 55, 56, 57, 57]
```

2026-12-04 48 → 2027-01-02 57（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a791a6885a45` · [字段定义](../../DATASET.md)*
