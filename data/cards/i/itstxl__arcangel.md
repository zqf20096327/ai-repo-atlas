# itstxl/arcangel

⭐ 76 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/itstxl/arcangel) · 组织维护

**面向 Intel Arc Xe2 GPU 的本地 LLM 推理引擎**

为 Intel Arc B570/B580、Arc Pro B50/B60/B70 及 Lunar Lake 130V/140V 显卡构建的 SYCL 推理引擎，运行 Inkling 2 Mini 与 Qwen4-35B-A3B 两个编码模型，提供 OpenAI 兼容 API 供 opencode 等 coding agent 直接调用。机制包括按模型调优的内核、expert offloading（专家驻留系统内存由 CPU 计算）、投机解码、按显卡型号内存配置的量化与上下文配方；一键安装脚本检测显卡并部署服务，支持原生或 Docker 运行，API 默认仅监听 localhost。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向 Intel Xe2 显卡的 SYCL C++ 推理引擎，内核按模型调优
- expert offloading 与投机解码（copy drafting、DFlash2、MTP）
- 提供 OpenAI 兼容 API，opencode 等 coding agent 可直接接入
- 一键安装脚本检测显卡、按显存选择量化与上下文配方，支持 Docker

## 适用场景

- 在 Intel Arc B580 等 Xe2 显卡上本地运行编码模型
- 为 opencode 等 coding agent 提供本地 OpenAI 兼容后端
- 显存不足时通过专家卸载到系统内存运行更大量化或更长上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  An inference engine built for Intel Xe2, running on your own machine.
> L19: B580, the Arc Pro B50, B60 and B70, and the Arc 130V and 140V in Lunar Lake laptops. It serves an OpenAI-compatible
> L27: - **One command.** The installer detects the card, picks the model and sets up the server and opencode,

## 星数曲线

```mermaid
xychart-beta
    title "itstxl/arcangel 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 82
    line [16, 19, 22, 29, 34, 36, 45, 50, 55, 59, 63, 66, 71, 72, 74, 76, 76]
```

2026-11-29 16 → 2026-12-19 76（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7e12c252ea59` · [字段定义](../../DATASET.md)*
