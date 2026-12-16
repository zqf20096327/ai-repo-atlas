# ROCm/FastFlowLM

⭐ 2,161 · C++ · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/ROCm/FastFlowLM) · [官网](http://fastflowlm.com/) · 组织维护

**在 AMD Ryzen AI NPU/iGPU 上本地运行 LLM 的运行时**

面向 Ryzen AI PC 的本地 LLM 推理运行时，提供 CLI 与本地 Server（默认端口 52625，暴露 REST 与 OpenAI 兼容 API），支持视觉、音频、嵌入与 MoE 模型，长上下文最高 256k tokens。Windows 提供 flm-setup.msi 安装包，Linux 支持 glibc 2.43 以上环境；NPU 后端引擎、内核与权重转换器已在 flm-dev-kit/ 开源。要求 XDNA2 NPU 与 32.0.203.311 以上 NPU 驱动；NPU 二进制内核不开源但可免费商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 一条命令运行模型，Server 模式提供 REST 与 OpenAI 兼容 API
- NPU 后端引擎、内核（.xclbin）与权重转换器在 flm-dev-kit/ 开源（MIT）
- 支持 HuggingFace 与 ModelScope 下载模型（--modelscope）
- 覆盖 NPU 与 iGPU（hip-ep 后端），无需独立显卡

## 适用场景

- 在 Ryzen AI 笔记本上离线运行 LLM/VLM 对话
- 通过 OpenAI 兼容 API 接入本地应用
- 本地网页/弹幕翻译等端侧推理场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: FastFlowLM runs LLMs with **Vision**, **Audio**, **Embedding**, and **MoE** support on AMD Ryzen™ AI, on both the *
> L108: - 🧰 Simple CLI and API (REST and OpenAI API)

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/FastFlowLM 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2043 --> 2169
    line [2053, 2055, 2056, 2064, 2072, 2075, 2079, 2086, 2091, 2094, 2100, 2102, 2107, 2112, 2114, 2115, 2116, 2121, 2142, 2144, 2150, 2154, 2156, 2159]
```

2026-11-17 2,053 → 2026-12-16 2,159（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3ad2526e52cc` · [字段定义](../../DATASET.md)*
