# MacPaw/Fast-dLLM-mlx

⭐ 14 · Python · Apache-2.0 · 推送 2026-11-19 · [GitHub](https://github.com/MacPaw/Fast-dLLM-mlx) · 组织维护

**在 Apple Silicon 上以 MLX 运行扩散语言模型的推理引擎**

NVLabs/Fast-dLLM 思路在 MLX 上的实现，面向 Apple Silicon 上的 Dream 式扩散语言模型，提供免训练的推理加速：Dream 架构推理、双缓存解码、按概率阈值并行生成 token，并新增 DiffusionGemma 推理路径与模板填充锚点功能。附带多个基准脚本（Fast-dLLM、Dream、Qwen mlx_lm），输出 CSV/JSON 摘要；README 说明样本有限、结果仅具方向性参考价值。安装通过 uv sync 或 pip install -e . 从源码完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Dream 架构扩散语言模型的 MLX 推理实现
- 双缓存解码与概率阈值并行 token 生成
- DiffusionGemma 推理路径与模板填充（固定锚点去噪）
- 基准脚本输出 CSV/JSON 摘要并支持自定义提示集

## 适用场景

- 在 Mac 上本地运行和加速 Dream/DiffuCoder 等扩散语言模型
- 对比 Fast-dLLM MLX 变体与 mlx-vlm、mlx_lm 基线的生成速度
- 对扩散模型输出做模板锚点结构控制

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: `Fast-dLLM-mlx` implements Dream architecture inference in MLX for Apple Silicon.
> L10: inference speedups for Dream models running on MLX.
> L16: - Dream architecture inference in MLX

## 星数曲线

```mermaid
xychart-beta
    title "MacPaw/Fast-dLLM-mlx 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ea26b8b1dd90` · [字段定义](../../DATASET.md)*
