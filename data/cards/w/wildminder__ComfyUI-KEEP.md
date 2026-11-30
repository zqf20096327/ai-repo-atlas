# wildminder/ComfyUI-KEEP

⭐ 81 · Python · Apache-2.0 · 推送 2026-11-08 · [GitHub](https://github.com/wildminder/ComfyUI-KEEP) · 个人维护

**给 ComfyUI 用户提供视频人脸超分辨率的节点包**

将 ECCV 2024 的 KEEP 算法（Kalman-Inspired Feature Propagation）移植为 ComfyUI 的三个 V3 节点：加载模型、单图人脸修复、帧序列修复。序列路径通过光流在帧间传播特征，保持人脸一致性。权重在首次运行时自动下载并以 sha256 校验；模型包只在节点运行时占用 GPU。节点代码采用 Apache-2.0，但 KEEP 权重与内置的 basicsr/facelib 为 S-Lab License 1.0，仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 V3 节点：模型加载、单图修复、帧序列修复（光流传播）
- 支持四种人脸检测器：RetinaFace（ResNet50/MobileNet0.25）与 YOLOv5（n/l）
- 可接入任意 ComfyUI UPSCALE_MODEL 处理背景与人脸区域
- 权重首次运行自动下载并做 sha256 校验

## 适用场景

- 修复视频中人脸模糊的帧序列并保持人脸一致
- 对单张人脸图像做超分辨率修复
- 在 ComfyUI 工作流中搭配自定义放大模型使用

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: ComfyUI custom node pack for video face super-resolution — the
> L16: **KEEP** (*Kalman-Inspired FEaturE Propagation for Video Face Super-Resolution*, ECCV 2024) restores faces in video

## 星数曲线

```mermaid
xychart-beta
    title "wildminder/ComfyUI-KEEP 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-20", "2026-11-30"]
    y-axis "stars" 70 --> 82
    line [71, 72, 79, 80, 81, 81]
```

2026-10-28 71 → 2026-11-30 81（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `05ad82913fc6` · [字段定义](../../DATASET.md)*
