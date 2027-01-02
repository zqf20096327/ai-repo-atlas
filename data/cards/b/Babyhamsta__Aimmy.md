# Babyhamsta/Aimmy

⭐ 1,682 · C# · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Babyhamsta/Aimmy) · 组织维护

**面向操作障碍玩家的 AI 瞄准辅助工具（YOLOv8 检测）**

基于 DirectML、ONNX 与 YOLOv8 的屏幕识别瞄准对齐器：截取游戏画面后由本地硬件运行 AI 检测玩家位置，结合用户自定义的 X/Y 轴偏移与 FOV 调整鼠标移动。面向瞄准困难的玩家（身体障碍、视障、反应时间训练等）。提供图形界面、通用 ESP 高亮、5 种鼠标移动方式、模型热切换与模型/配置商店，内置预训练模型并支持社区模型下载。安装需 .NET Runtime 8 与 Visual C++ Redistributable，从 Releases 下载运行。README 明确声明本项目为 source-available 而非开源，且禁止商业分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- DirectML + ONNX + YOLOv8 本地检测，AMD/NVIDIA GPU 均可运行
- 通用 ESP 高亮与 5 种鼠标移动方式可切换
- 模型与配置商店支持热切换，含社区模型仓库
- 内置数千张图像训练的模型，并提供自训练教程

## 适用场景

- 为瞄准困难的玩家提供本地 AI 瞄准对齐
- 为不同游戏切换社区模型与配置
- 用 ESP 高亮辅助区分画面中的角色

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: Unlike most AI-Based Aim Alignment Mechanisms, Aimmy utilizes DirectML, ONNX, and YOLOV8 to detect players, offering
> L42: When you press the trigger binding, Aimmy will capture the screen and run the image through AI recognition powered 
> L47: 2. DirectML + ONNX + YOLOv8 AI Detection Algorithm

## 星数曲线

```mermaid
xychart-beta
    title "Babyhamsta/Aimmy 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1629 --> 1686
    line [1633, 1634, 1637, 1642, 1646, 1647, 1659, 1665, 1666, 1667, 1666, 1665, 1667, 1668, 1670, 1671, 1672, 1674, 1677, 1678, 1679, 1681, 1682, 1682]
```

2026-12-04 1,633 → 2027-01-02 1,682（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `eebebe007e24` · [字段定义](../../DATASET.md)*
