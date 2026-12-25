# healthonrails/annolid

⭐ 65 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/healthonrails/annolid) · 组织维护

**多动物行为标注与追踪的桌面/CLI 平台，供行为研究者使用**

Annolid 提供桌面标注 GUI（annolid）与组合式 CLI（annolid-run），覆盖多动物分割、姿态与身体部位追踪、定量行为与 ethogram 报告、离线 3D 动物数字孪生，以及可选多模态助手 Annolid Bot。从单帧标注种子出发用 Cutie/SAM3/YOLO 等后端传播掩码与关键点，配合 Track QC、Identity Governor 审计追踪异常；导入导出 DeepLabCut/SLEAP/NWB 等格式。默认精简安装，重型运行时（PyTorch、ONNX Runtime 等）按需获取。许可证为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单帧种子标注跨视频传播掩码与 14 关键点骨架
- Track QC / Bidirectional Cutie / Identity Governor 审计与修复身份交换
- 导入导出 DeepLabCut、SLEAP、NWB (ndx-pose) 等互操作格式
- 离线 Three.js + MuJoCo 数字孪生（Mouse/Rat v2/Drosophila FlyBody）

## 适用场景

- 实验室视频记录的多动物追踪与身份核对
- 定量行为学分析并导出发表级 HTML5/SVG 报告
- 构建可复用的姿态检测与追踪模型
- 用合成数据集做 Sim-to-Real 并远程训练

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: Annolid combines a fast desktop annotation GUI (`annolid`), a composable CLI (`annolid-run`), multi-animal segmenta
> L42: |**Estimate pose & interoperate**|Train and deploy **FastPose** (PyTorch, ONNX, INT8), track sparse keypoints with 

## 星数曲线

```mermaid
xychart-beta
    title "healthonrails/annolid 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 59 --> 66
    line [60, 62, 63, 64, 65, 65]
```

2026-11-26 60 → 2026-12-25 65（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6db855e17e3f` · [字段定义](../../DATASET.md)*
