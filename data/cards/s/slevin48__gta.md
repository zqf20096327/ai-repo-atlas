# slevin48/gta

⭐ 49 · Jupyter Notebook · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/slevin48/gta) · 个人维护

**在 GTA V 中录制数据并训练自动驾驶模型的工具集**

面向在 Grand Theft Auto V 中实现自动驾驶的学习型项目，流程分三步：录制数据（xbox_remote 记录 Remote Play 窗口与 Xbox 手柄模拟量，或用 1_collect_data 配 PyWin32 记录屏幕与键盘）、数据集回放浏览器（按日期列出会话、逐帧回放、显示转向/油门/刹车时间线，仅需 numpy 与 opencv-python）、以及用 TensorFlow 训练模型（附 CPU 与 GPU 训练耗时记录）。项目沿用 sentdex 教程思路，旧 PS4 方案保留在 ps4 分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- xbox_remote 无需适配器同步录制画面与手柄模拟量
- --legacy 兼容旧的 9 类键盘数据格式
- Web 版数据集浏览器按帧回放并展示控制器状态与操作时间线
- 提供 TensorFlow 训练脚本及 CPU/GPU 训练耗时参考

## 适用场景

- 在 GTA V 中录制驾驶画面与操控数据构建数据集
- 回放和检查已录制的驾驶数据会话
- 用 TensorFlow 训练基于画面的驾驶模型

## 场景标签

 · 领域:计算机视觉/自动驾驶研究

## 证据(README 行号)

> L8: The goal of this project is to develop a self-driving car in Grand Theft Auto V like in this example:
> L56: ## 3. Train model
> L58: ### Tensorflow

## 星数曲线

```mermaid
xychart-beta
    title "slevin48/gta 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-12-21 49 → 2026-12-25 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7f7cf687aed0` · [字段定义](../../DATASET.md)*
