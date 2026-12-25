# threedle/dynamesh

⭐ 10 · Python · MIT · 推送 2026-10-06 · [GitHub](https://github.com/threedle/dynamesh) · [官网](https://threedle.github.io/dynamesh/) · 组织维护

**给研究者用的 3D 网格动态纹理生成方法实现**

论文 DynaMesh 的官方实现：输入无纹理网格与描述效果的视频帧序列，输出几何固定、纹理逐帧演化的单网格与每帧纹理图。机制上以 TRELLIS.2 为冻结的 image-to-3D 骨干，按形状拟合低秩适配器（LoRA），并对条件在时间窗口内做混合以保持时序一致性；几何全程只编码一次。提供 bake/render/export 三个推理脚本与训练脚本，依赖 HuggingFace 上的 gated 模型（需人工批准），训练峰值显存约 21.2 GB（A40 实测）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结 TRELLIS.2 骨干 + 按形状拟合低秩适配器恢复细节
- 网格整序列只编码一次，几何恒定，输出单网格 + 每帧纹理图
- 支持导出 GLB/PLY 与转台视频渲染，固定单卡下结果逐位可复现
- demo 提供条件缓存 cond_cache.pt，可跳过 gated 模型复现演示

## 适用场景

- 给无纹理 3D 模型生成随时间演化的表面效果
- 复现论文的 video-to-4D/纹理生成对比实验
- 将 lava 等动态效果迁移到训练时未见过的形状

## 场景标签

`微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: We present DynaMesh, a dynamic texture generation method for 3D meshes. Given a textureless shape and a text prompt
> L41: Training (`train.py`) peaks at 21.2 GB of GPU memory, and inference (`bake.py`/`render.py`/`export.py`) at around 1
> L44: DynaMesh fits adapters onto a frozen TRELLIS.2 generator. A copy of its `trellis2` package ships under `./trellis2/

## 星数曲线

```mermaid
xychart-beta
    title "threedle/dynamesh 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6 --> 11
    line [7, 10, 10]
```

2026-10-18 7 → 2026-12-25 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `51ba396ff600` · [字段定义](../../DATASET.md)*
