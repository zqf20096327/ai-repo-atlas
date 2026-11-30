# perfectgf/lora-dataset-studio

⭐ 406 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/perfectgf/lora-dataset-studio) · [官网](https://perfectgf.github.io/lora-dataset-studio/) · 组织维护

**本地图像/视频 AI 工作室：数据集构建与 LoRA 训练**

以浏览器为界面的本地工作室，底层运行 ComfyUI 但免节点图编排。覆盖 81 个工具：图像生成与编辑、视频片段（最长 15 秒）、放大、去水印/去背景，以及从单张参考照生成数据集、自动写 caption、调用 ai-toolkit 训练 LoRA 并对比 checkpoint。Windows 提供免安装 ZIP，另支持 Docker/Pinokio/RunPod；核心导入与手动标注无需 GPU，本地生成与训练有按任务的显存下限表。免费版与需会员的 member edition 功能分开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从一张参考照片生成 Character/Concept/Style 数据集并自动写 caption
- 通过 ai-toolkit 免配置训练 LoRA，支持本地与 vast.ai 云端训练
- Image Bank 对大文件夹做评分、去重、聚类与覆盖度建议
- 同 seed 渲染各 checkpoint 并按人脸相似度排序对比

## 适用场景

- 为自己的角色/画风构建数据集并训练 LoRA
- 批量整理和筛选本地大图片文件夹中的素材
- 无节点图地使用本地 ComfyUI 模型生成和编辑图像
- 在租用 GPU 上并行跑多组训练对比设置

## 场景标签

`图像生成` `视频生成` `微调` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **One local studio for AI images and video: create, edit, upscale, animate and train, on your own PC.**
> L10: - **Train your own models**: LDS builds the dataset from one photo or a big folder, writes the captions, trains the

## 星数曲线

```mermaid
xychart-beta
    title "perfectgf/lora-dataset-studio 星数(近 20 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 309 --> 414
    line [318, 319, 324, 325, 326, 329, 317, 342, 350, 351, 352, 355, 357, 359, 362, 365, 382, 384, 401, 406]
```

2026-10-28 318 → 2026-11-30 406（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d8ad7a3833ab` · [字段定义](../../DATASET.md)*
