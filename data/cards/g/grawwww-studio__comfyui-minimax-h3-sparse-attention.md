# grawwww-studio/comfyui-minimax-h3-sparse-attention

⭐ 9 · MIT · 推送 2026-12-24 · [GitHub](https://github.com/grawwww-studio/comfyui-minimax-h3-sparse-attention) · 组织维护

**ComfyUI 上 MiniMax H3 图生视频的提速工作流与实测数据集**

提供一组 ComfyUI 工作流 JSON 与测量数据：在 20 步的 MiniMax H3 图生视频（含声音）基础上，叠加 LightX2V 的 4 步 LoRA 与 ComfyUI 内置的 Model Sparse Attention 节点，作者实测单卡 RTX 4090 上每段剪辑耗时从 493 秒降至 62 秒。仓库不含模型权重，需自行下载约 42 GB 的模型、LoRA、文本编码器与 VAE 文件；包含主工作流（仅 ComfyUI 核心节点）、可选 pi-H3 工作流（需额外自定义节点）、runs.csv 逐次测量结果与限制说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主工作流仅用 ComfyUI 核心节点（4 步 LoRA + 稀疏注意力节点）
- 附四场景中位数测量表与逐次运行的 runs.csv
- 提供 16 GB / 8 GB 显存受限运行（--reserve-vram）的实测数据
- 不隶属 MiniMax、LightX2V、ComfyUI 或 pi-H3 作者

## 适用场景

- 有首帧图片想加快 MiniMax H3 出片速度
- 在 RTX 4090 上复现或核对图生视频耗时数据
- 对比稀疏注意力开/关的输出差异与耗时

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L16: No model weights are in this repository.
> L25: |`results/`|The measurements: tables, one line per run (`runs.csv`), and the four prompts.|

## 星数曲线

```mermaid
xychart-beta
    title "grawwww-studio/comfyui-minimax-h3-sparse-attention 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 10
    line [5, 6, 7, 8, 9, 9]
```

2026-12-26 5 → 2027-01-02 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b9a4602631a3` · [字段定义](../../DATASET.md)*
