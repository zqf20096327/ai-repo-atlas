# Hearmeman24/ComfyUI-LoRAPlotNode

⭐ 44 · Python · 推送 2026-07-08 · [GitHub](https://github.com/Hearmeman24/ComfyUI-LoRAPlotNode) · 个人维护

**ComfyUI 节点：批量测试 LoRA 不同强度并生成对比图**

一个 ComfyUI 自定义节点，用于在工作流中测试多个 LoRA 模型的不同强度值：按 LoRA-强度组合自动生成 model/clip 对，最多支持 10 个 LoRA 与逗号分隔的强度列表；配套 Image Saver 节点在图片上叠加 LoRA 名称与强度文字便于识别。性能方面提供 LoRA 字典缓存、按尺寸的字体缓存，减少重复磁盘 I/O。安装方式为 git clone 到 custom_nodes 目录后重启 ComfyUI，依赖 ComfyUI、Pillow、NumPy、PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个工作流内测试多个 LoRA 的多组强度值
- 自动生成每个组合的 model/clip 输出对与元数据字符串
- Image Saver 节点支持自定义文字颜色、背景、字号等叠加参数
- LoRA 文件内存缓存（最多 10 个）与字体缓存优化

## 适用场景

- 为工作流挑选合适的 LoRA 强度取值
- 批量对比多个 LoRA 在同一模型上的效果
- 生成带标注的对比图用于记录与分享

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A custom ComfyUI node for testing multiple LoRA models across different strength values. Automatically generates mod
> L7: - Test multiple LoRAs with different strength values in a single workflow

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/ComfyUI-LoRAPlotNode 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 42 --> 45
    line [43, 44, 44]
```

2026-12-21 43 → 2026-12-25 44（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `28194e90dde0` · [字段定义](../../DATASET.md)*
