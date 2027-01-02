# kingjones30/superroc

⭐ 38 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kingjones30/superroc) · [官网](https://kingjones30.github.io/superroc/) · 个人维护

**面向 AMD Strix Halo 的 LLM 推理引擎与兼容 API 服务器**

针对 AMD Strix Halo（Ryzen AI Max+ 395，gfx1151，最高 128GB 统一内存）的 LLM 推理引擎，以 GGUF（含 4-bit ROCmFP4）格式服务模型，提供 OpenAI 与 Anthropic 兼容服务器、MTP/DSpark/DFlash2 投机解码、可从任意历史状态恢复的 prompt cache，并可作为 AMD Lemonade 的后端接入。附带独立 GGUF 量化工具 superroc-quant，支持多模型家族与各格式原生工具调用。需在装有 ROCm 的 Linux 机器上从源码构建，其他 RDNA GPU 仅有预览构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ROCmFP4/ROCmFPX 4-bit GGUF 类型在加载器、内核与服务路径的完整支持
- MTP/DSpark/DFlash2 投机解码与 prompt-cache 快照
- OpenAI 与 Anthropic 兼容服务器，可作为 Lemonade 的 drop-in 后端
- 独立量化器 superroc-quant，提供多种 ROC 量化配方

## 适用场景

- 在 Ryzen AI Max+ 395 本地运行大参数 GGUF 模型
- 为 Lemonade 替换后端推理引擎
- 通过 OpenAI/Anthropic 兼容 API 接入本地模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L18: Super Roc is an LLM inference engine for AMD Strix Halo: Ryzen AI Max+ 395 systems with the Radeon 8060S GPU (`gfx1
> L19: and up to 128 GB of unified memory. It serves GGUF models, including 4-bit ROCmFP4 builds, through an OpenAI- and
> L25: Super Roc is its own engine project. Issues, pull requests and forks are welcome.

## 星数曲线

```mermaid
xychart-beta
    title "kingjones30/superroc 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 41
    line [6, 7, 10, 11, 26, 28, 29, 32, 36, 37, 38, 38]
```

2026-12-04 6 → 2027-01-02 38（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1223d65f39e2` · [字段定义](../../DATASET.md)*
