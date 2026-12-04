# aaron888hacker/-yolov8-

⭐ 96 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/aaron888hacker/-yolov8-) · [官网](https://aaron888hacker.github.io/-yolov8-/) · 个人维护 · 中文 README

**基于 YOLOv8-Pose 的坐姿检测 GUI，识别低头驼背等姿态**

以 Tkinter GUI 封装 YOLOv8-pose 预训练模型的实时姿态检测程序：支持图片、视频文件与摄像头输入，检测 17 个 COCO 关键点，并按颈部/躯干角度与肩高差判断正常坐姿、低头、驼背、左右侧倾等 11 类姿态标签。提供置信度、IOU、姿态阈值的实时调节，支持多人检测、骨架绘制与中文标签。依赖 ultralytics 与 opencv-python，需自行下载预训练权重文件；无需训练，CPU 可运行，测试环境为 Windows/Ubuntu。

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

- 基于 YOLOv8-pose 检测 17 个 COCO 关键点
- 按颈部/躯干角度与肩高差输出 11 类姿态标签
- Tkinter GUI 实时调节置信度、IOU、姿态阈值
- 支持多人检测与摄像头实时运行（30fps+）

## 适用场景

- 用摄像头实时监测坐姿并标注低头、驼背等状态
- 对图片或本地视频进行人体姿态检测分析
- 课堂或办公场景下多人姿态识别与标注

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11:  开箱即用的 YOLOv8-Pose 坐姿识别 GUI 图片 / 摄像头实时检测 17 个关键点，自动判断正常坐姿、低头、驼背、左右侧倾
> L33: - 🧠 **高精度姿态估计**：基于 YOLOv8-pose，支持 17 个 COCO 关键点

## 星数曲线

```mermaid
xychart-beta
    title "aaron888hacker/-yolov8- 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 84 --> 97
    line [85, 89, 91, 94, 96]
```

2026-11-29 85 → 2026-12-04 96（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6bedb93f8bfb` · [字段定义](../../DATASET.md)*
