# lonecatone23/ComfyUI_LC_MaskMaker_nodes

⭐ 32 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC_MaskMaker_nodes) · 个人维护

**为 ComfyUI 提供蒙版/分割/扩图等 34 个图像处理节点**

lonecatone23 发布的 ComfyUI 自定义节点包（v0.30.6，34 个 Python 节点），覆盖蒙版绘制与精修、SAM 3 面部/手部 detailer、人物与背景分割（BiRefNet）、图像修复与外扩、360 全景取景、表情编辑、脸部裁切、旧照片损伤检测与图层混合等。模型按需加载，LC123 节点包保持无依赖，两者互为配套。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SAM 3 驱动的 Touch Mask 与面部/手部智能 detailer
- BiRefNet 背景移除并复用 ComfyUI 内置加载器
- trimap 式蒙版精修（vitmatte/guided_filter）
- 34 个节点，模型按需加载

## 适用场景

- 为图像修复流程精确圈选目标物体蒙版
- 批量抠图并替换或纯色背景
- 从 360 全景图生成多角度场景视图
- 修复老照片扫描件的划痕与污点

## 场景标签

`图像生成` `图像视频处理` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L3: Mask, matting, segmentation and image-adjustment nodes for ComfyUI by lonecatone23.
> L8: - **Version:** 0.30.6 · **34 Python nodes**

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/ComfyUI_LC_MaskMaker_nodes 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-26 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4dfd372210d4` · [字段定义](../../DATASET.md)*
