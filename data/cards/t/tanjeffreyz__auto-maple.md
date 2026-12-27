# tanjeffreyz/auto-maple

⭐ 740 · Python · 推送 2026-12-27 · [GitHub](https://github.com/tanjeffreyz/auto-maple) · 个人维护

**用机器学习与计算机视觉自动玩 MapleStory 的 AI 机器人**

Auto Maple 通过模拟按键操控 2D 横版 MMORPG MapleStory：用 OpenCV 模板匹配定位小地图并追踪角色位置，结合 A* 算法计算最短路径；角色技能由社区编写的 Python 命令书（command book）定义，行动路线由用户编辑的 CSV 例程（routine）描述并经内置编译器解析执行；符文解谜环节使用颜色过滤与 Canny 边缘检测预处理后调用自训练 TensorFlow 模型推理。安装需 Python3、CUDA Toolkit、Git，从发布包解压后 pip 安装依赖运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenCV 模板匹配追踪小地图内角色位置
- A* 搜索计算路径提升例程执行精度与速度
- 自训练 TensorFlow 模型自动解符文谜题
- 模块化命令书机制支持任意职业角色

## 适用场景

- 让 AI 机器人按例程自动完成游戏地图的移动与技能释放
- 为不同职业编写命令书扩展可用角色
- 自动解决游戏中的符文方向键谜题

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Auto Maple is an AI bot that plays MapleStory, a 2D side-scrolling MMORPG, using simulated key presses, TensorFlow m
> L41: Auto Maple has the ability to automatically solve "runes", or in-game arrow key puzzles. It first uses OpenCV's col

## 星数曲线

```mermaid
xychart-beta
    title "tanjeffreyz/auto-maple 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 733 --> 741
    line [734, 735, 736, 737, 738, 737, 738, 740, 740]
```

2026-11-23 734 → 2026-12-22 740（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3135b6f7cb18` · [字段定义](../../DATASET.md)*
