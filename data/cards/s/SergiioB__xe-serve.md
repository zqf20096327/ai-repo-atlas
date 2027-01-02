# SergiioB/xe-serve

⭐ 237 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护

**面向 Intel Arc Battlemage GPU 的 C++20 本地 LLM 推理引擎**

基于 Intel Level-Zero 构建的 C++20 LLM 推理服务引擎，针对 Linux 下的 Intel Arc Battlemage 独显（B570/B580/Pro B50/B60/B65/B65 Super/B70）。原生执行自研 KroQ（Apache-2.0）量化及 EXL3、XeBit、MXFP4、FP8 等 7 种格式，无需 oneAPI/SYCL/Python/PyTorch，通过 g++ 编译或预构建 tarball/Docker 安装。提供 OpenAI Chat、Anthropic Messages、OpenAI Responses 兼容 API，支持无损投机解码、三层 VRAM→RAM→NVMe MoE 流式加载、1M 单卡上下文与多卡张量/流水线并行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生执行 KroQ、EXL3、XeBit、MXFP4、FP8、INT4 QAT、BF16 共 7 种量化格式
- 暴露 OpenAI Chat、Anthropic Messages（/v1/messages）与 OpenAI Responses（/v1/responses）API
- 三层 VRAM→RAM→NVMe MoE 专家流式加载，支持 16 GB RAM PC 与 10–32 GB VRAM 卡型
- 支持 12 个模型引擎与多卡扩展（--tp 2 / --pp auto / --ep 2）

## 适用场景

- 在 Intel Arc Battlemage 显卡上本地运行量化 LLM 并对外提供 OpenAI 兼容 API
- 用 16 GB 内存的 PC 借助 NVMe 卸载运行大参数 MoE 模型
- 为 claude/codex/opencode 等编码 Agent 提供本地推理后端
- 在本地复现并提交真实采样（T>0）硬件基准报告

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: xe-serve: Standalone C++20 Level-Zero Inference Engine for Intel Arc
> L14: `xe-serve` is a standalone C++20 LLM inference engine built directly on Intel Level-Zero with prebuilt, 0-spill Xe2
> L19: - **Quality-first serving:** exposes OpenAI Chat, Anthropic Messages (`/v1/messages`), and OpenAI Responses (`/v1/r

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/xe-serve 星数(近 25 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 252
    line [18, 25, 39, 56, 69, 78, 87, 95, 108, 115, 125, 129, 134, 142, 150, 155, 157, 158, 160, 168, 173, 187, 194, 231, 231]
```

2026-12-06 18 → 2027-01-02 231（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `4d477f035628` · [字段定义](../../DATASET.md)*
