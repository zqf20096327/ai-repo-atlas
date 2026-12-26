# magiccodingman/MagicQuant

⭐ 59 · C# · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/magiccodingman/MagicQuant) · 个人维护

**为 llama.cpp 发现混合精度 GGUF 量化方案的命令行工具**

MagicQuant 是面向 llama.cpp 的混合精度 GGUF 发现引擎：读取已有量化方案中的真实张量分配，测量各权重组的尺寸/保真度权衡，预测并评估新组合，导出带模型卡与张量清单的发布。支持从外部 GGUF（如 Unsloth 方案）学习张量分配、在兼容权重上克隆已有配方、冻结指定优化张量等。以 .NET 全局工具分发，依赖本地 llama.cpp 工具链与 Python 依赖，Linux 为已测试平台，Windows 完整流程未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 stock 与外部 GGUF 学习张量精度分配，组合发现混合量化方案
- 张量图复用已有编码，无需重建完整 GGUF 即可评估候选配方
- 支持冻结指定张量（如 NVFP4 载荷）并仅优化其余部分
- 导出模型卡、测量结果与张量清单供复现与克隆

## 适用场景

- 在固定存储预算下寻找该模型更合适的量化精度分配
- 把已发布的量化配方克隆到相关微调模型上本地基准测试
- 保护已优化张量的同时对其余权重继续压缩

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: MagicQuant is an open-source **mixed-precision GGUF discovery engine for llama.cpp**. Give it a model and a questio
> L37: MagicQuant is not another inference runtime or a guarantee that every model can be made smaller without a loss of c
> L94: dotnet tool install --global MagicQuant

## 星数曲线

```mermaid
xychart-beta
    title "magiccodingman/MagicQuant 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-26"]
    y-axis "stars" 48 --> 60
    line [49, 59, 59]
```

2026-11-27 49 → 2026-12-26 59（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2008aaf8747e` · [字段定义](../../DATASET.md)*
