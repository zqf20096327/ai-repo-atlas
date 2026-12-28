# XHToken/Spark-MLX-LLM

⭐ 18 · Python · Apache-2.0 · 推送 2026-11-02 · [GitHub](https://github.com/XHToken/Spark-MLX-LLM) · 个人维护

**Spark 模型在 Apple Silicon 上的本地推理与部署工具**

基于 MLX 与 MLX LM 构建，面向 Spark 2.6/2.5 模型的本地推理项目：提供 BF16/INT4 检查点到 MLX 格式的转换、INT4/INT8/BF16 混合精度量化、DSpark 合并检查点的投机解码，以及针对 Apple Silicon 的 QKV/RoPE、INT8 KV attention 算子优化。接口覆盖 CLI 生成与对话、Python API 和本地 HTTP 服务。推理需 Metal 或 CUDA GPU，模型转换可在 CPU 运行；W8A8 加速需 Apple M5 或更新芯片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BF16/INT4 检查点转 MLX 格式与混合精度量化（INT4/INT8/BF16）
- DSpark 投机解码：目标/草稿合并检查点，独立采样设置
- Apple Silicon 专属算子优化，按配置/设备/输入形状选择
- CLI、Python 生成与流式 API、HTTP 服务三种接口

## 适用场景

- 在 Apple Silicon Mac 上本地运行 Spark 模型生成文本
- 通过本地 HTTP 服务向其他应用提供模型推理
- 将压缩检查点转换为 MLX 格式并调整量化方案

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Spark-MLX-LLM is a local inference project for **Spark 2.6 and Spark 2.5**, built on
> L11: model conversion, text generation, interactive chat, and HTTP serving to make
> L53: Inference requires a Metal or CUDA GPU; model conversion runs on CPU.

## 星数曲线

```mermaid
xychart-beta
    title "XHToken/Spark-MLX-LLM 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-26", "2026-12-28"]
    y-axis "stars" 15 --> 19
    line [17, 16, 17, 16, 17, 18, 18]
```

2026-11-29 17 → 2026-12-28 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `119a1395a03c` · [字段定义](../../DATASET.md)*
