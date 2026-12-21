# the-aSak/ComfyUI-KSR-Unofficial

⭐ 26 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/the-aSak/ComfyUI-KSR-Unofficial) · 个人维护

**在 ComfyUI 中原生运行 Kandinsky 图像超分模型的节点包**

为 ComfyUI 提供社区实现的原生节点，加载 Kandinsky Lab 的 Kandinsky ImageSR 2.0（5B 一步扩散超分模型，支持 x2/x4 放大，无文本编码器）。transformer 基于 ComfyUI 自身的 ops 与显存管理实现，支持部分 offload、fp8 权重与 ComfyUI 注意力后端，复用核心 Load VAE 节点加载 FLUX.1 VAE，无需额外 Python 包。图像按分块处理（VAE 编码→transformer 一步→Hanning 窗混合解码），输出在系统内存拼装，结果确定性（无种子）。限制：仅支持 18 个已标定 t 值，生成式放大可能改写小文字。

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

- 原生实现于 ComfyUI ops/显存管理，支持 fp8 权重与部分 offload
- 分块三阶段管线（编码→一步 transformer→Hanning 混合解码），确定性输出
- 提供 basic 与 groundtruth 对比示例工作流及自建模型权重脚本

## 适用场景

- 在 ComfyUI 工作流中对 512px 输入做 x2/x4 图像放大
- 与 bicubic 等传统插值方法做对比测试
- 本地 GPU 环境下批量放大 AI 生成图像或照片

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: ComfyUI nodes for Kandinsky ImageSR 2.0 by Kandinsky Lab,
> L10: The transformer is implemented natively on ComfyUI's ops and memory management. It supports partial offloading,

## 星数曲线

```mermaid
xychart-beta
    title "the-aSak/ComfyUI-KSR-Unofficial 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 28
    line [4, 8, 9, 11, 16, 19, 20, 21, 23, 24, 26, 26]
```

2026-11-27 4 → 2026-12-21 26（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8b8beff91b30` · [字段定义](../../DATASET.md)*
