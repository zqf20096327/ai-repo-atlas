# tensorflow/tfx-bsl

⭐ 65 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/tensorflow/tfx-bsl) · 组织维护

**TFX 组件共享的基础库，供 TFX 用户与流水线作者使用**

TFX Basic Shared Libraries（tfx_bsl）是多个 TensorFlow Extended (TFX) 组件共享的 Python 库集合，供 TFDV、TFMA、TFT 等独立 TFX 库的用户、TFX 流水线作者与组件作者使用；仅 `tfx_bsl/public` 子模块导出的符号面向用户，且超过 1.0 后遵循语义化版本。每个 TFX 库的小版本会绑定特定小版本的 tfx_bsl。可通过 PyPI 安装稳定版或夜间版，也可用 Bazel 与 cibuildwheel 从源码构建；README 另给出与 apache-beam、pyarrow、tensorflow 等包的版本兼容矩阵。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 TFX 各组件共享的公共库代码
- 公开 API 限定在 tfx_bsl/public 子模块并遵循语义化版本
- 提供 PyPI 稳定包与夜间包两种安装渠道
- 给出与 Beam/pyarrow/TensorFlow 等依赖的版本兼容表

## 适用场景

- 为 TFX 流水线开发提供共享基础依赖
- 使用 TFDV/TFMA/TFT 时安装匹配版本的底层库
- 按兼容矩阵固定 tensorflow 与 apache-beam 版本组合

## 场景标签

 · 领域:机器学习工程/流水线基础设施

## 证据(README 行号)

> L6: TFX Basic Shared Libraries (`tfx_bsl`) contains libraries shared by many
> L7: TensorFlow eXtended (TFX) components.
> L10: direct use by TFX users__, including by standalone TFX library (e.g. TFDV, TFMA,

## 星数曲线

```mermaid
xychart-beta
    title "tensorflow/tfx-bsl 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 64 --> 66
    line [65, 65]
```

2026-11-25 65 → 2026-12-24 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d3fd48ca497f` · [字段定义](../../DATASET.md)*
