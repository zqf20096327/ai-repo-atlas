# SPEAR-UIC/LASSI

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/SPEAR-UIC/LASSI) · 组织维护

**用 LLM 在 CUDA/OpenMP 间翻译并行科学代码并自纠错的流水线**

面向 HPC 研究者的代码翻译流水线：调用 LLM 在 CUDA 与 OpenMP GPU offload 之间翻译科学代码，编译并运行生成结果，将编译器/运行时错误回传给 LLM 迭代修复直至可用。支持本地模型（Ollama、LM Studio）与任意 OpenAI 兼容 API 后端；附带可复现论文实验的 HeCBench 十个基准应用、LLM 等价性判官、多次计时与重复试验等可选开关。以 Jupyter notebook 与命令行两种前端提供，需 Linux、Python≥3.9 及相应编译工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编译-运行-报错回传的自纠错循环，直至代码可运行
- 多后端接入：Ollama/LM Studio/任意 OpenAI 兼容 API/Argo 网关
- 内置 HeCBench 十个应用的 CUDA 与 OpenMP 源码与运行参数
- 可选 LLM judge 等价性筛查、重复计时与 pass@k 重复试验

## 适用场景

- 把现有 CUDA 应用迁移到 OpenMP GPU offload
- 在 A100 等 NVIDIA GPU 上复现论文的翻译成功率实验
- 在无 GPU 的 CPU 环境先验证 OpenMP 方向翻译的正确性
- 批量评估多个本地/托管 LLM 的科学代码翻译能力

## 场景标签

`代码生成` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L9: LASSI translates parallel scientific GPU code between programming models with a large language model (LLM), and chec
> L11: LASSI works with open models served locally (Ollama, LM Studio) and with hosted models through any OpenAI-compatibl

## 星数曲线

```mermaid
xychart-beta
    title "SPEAR-UIC/LASSI 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d05ededcb0f0` · [字段定义](../../DATASET.md)*
