# Chunling1/OpenBIM-FloorPlan-AI

⭐ 14 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Chunling1/OpenBIM-FloorPlan-AI) · [官网](https://github.com/Chunling1/OpenBIM-FloorPlan-AI) · 个人维护 · 中文 README

**识别建筑平面图墙门窗构件并导出 IFC 的深度学习工具**

将 2D 建筑平面图（图片/扫描 PDF 转图）做语义分割，识别墙体、窗户、门三类构件，并把分割掩膜转换为 IFC 2x3 几何草模，附带度日数法能耗估算与浏览器端标注工具。推理支持 PyTorch CUDA（自动回退 CPU）与 ONNX Runtime CPU 两条路径；默认模型 M2-DA 做了面向黑底 CAD 施工图的域适应。安装需自建 Python 3.12 环境、下载公开权重；斜墙弧墙、门窗高度等几何量需人工复核，能耗结果仅供初步估算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UNet+ResNet34 模型，CubiCasa5K mIoU 0.787，含域适应训练流程
- ONNX Runtime CPU 推理路径，无需 GPU，单张 <1.5s
- 内置浏览器端像素标注工具，支持自定义数据集扩展
- 掩膜自动转 IFC 2x3 草模，门洞需经 door_state 确认后生成 IfcDoor

## 适用场景

- 把扫描或 CAD 平面图批量识别为墙门窗的结构化语义数据
- 为建筑能耗仿真准备 IFC 几何草模
- 用内置标注工具构建自己的平面图数据集
- 复现合成图基准与消融实验

## 场景标签

`目标检测` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L17: **OpenBIM FloorPlan AI** 是一个将 2D 建筑平面图（图片/扫描 PDF）自动转换为结构化语义数据的深度学习系统。系统自动识别 **墙体、窗户、门** 三大建筑构件，支持后续 BIM 建模和建筑能耗仿真。
> L222: 命令行和网页默认自动选择。具备 CUDA、相应的 PyTorch 环境和模型权重时优先使用 GPU FP32。CPU 侧优先选用可用的 ONNX 文件，只有公开的 `.pt` 权重时也能用 PyTorch 在 CPU 上运行。
> L230: |ONNX|`--backend onnx`|使用 ONNX Runtime 的 CPU 后端|

## 星数曲线

```mermaid
xychart-beta
    title "Chunling1/OpenBIM-FloorPlan-AI 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-09", "2026-12-31"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-01 12 → 2026-12-31 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `03d17ab04bd4` · [字段定义](../../DATASET.md)*
