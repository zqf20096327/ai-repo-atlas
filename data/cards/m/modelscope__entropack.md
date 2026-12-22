# modelscope/entropack

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/modelscope/entropack) · 组织维护 · 中文 README

**PyTorch 张量/模型权重的 GPU 熵编码压缩库**

面向 PyTorch 的通用张量压缩库：支持无损压缩（DFloat11、TileANS 方案）与按目标码率（0.001–11 bpp，含非整数）的有损压缩，覆盖 FP32/BF16/FP8/INT8 等 16 种 dtype，GPU 编解码后还原原始 shape 与 dtype。提供 CompressedLinear 层直接替换模型线性层权重，兼容 torch.compile，可用 state_dict 保存。需 Python 3.10+ 与 CUDA 版 PyTorch 2.10+，依赖 CuPy；另在 ModelScope 与 Hugging Face 发布扩散模型的预压缩权重包，可经 DiffSynth-Studio 加载。附 arXiv 论文与文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无损与有损两种压缩路径，目标码率支持非整数 bpp
- 16 种浮点/整数/布尔 dtype，GPU 编解码还原原始 shape 与 dtype
- CompressedLinear 层替换 torch.nn.Linear 权重，兼容 torch.compile 单图运行
- 提供扩散模型预量化权重包，可经 DiffSynth-Studio 加载

## 适用场景

- 压缩模型权重以降低存储占用并控制重建精度
- 用压缩线性层替换模型中的 Linear 层做推理
- 对需要精确恢复的张量做无损压缩存档

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: EntroPack is a general-purpose tensor compression library for PyTorch. It supports lossless
> L20:  them with `state_dict`. Compressed linear layers provide an integration for model weights.
> L71: `CompressedLinear.from_linear` compresses an existing `torch.nn.Linear`'s weights using

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/entropack 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-03", "2026-12-13", "2026-12-22"]
    y-axis "stars" 29 --> 33
    line [30, 31, 30, 32, 32]
```

2026-11-23 30 → 2026-12-22 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d703a860361d` · [字段定义](../../DATASET.md)*
