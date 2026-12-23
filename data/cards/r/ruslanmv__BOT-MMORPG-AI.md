# ruslanmv/BOT-MMORPG-AI

⭐ 330 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ruslanmv/BOT-MMORPG-AI) · [官网](https://ruslanmv.com/BOT-MMORPG-AI/) · 个人维护

**观看玩家操作并学习模仿的 MMORPG 自动打怪 AI 助手**

基于 PyTorch 的游戏自动化工具：录制玩家 10–15 分钟操作后训练神经网络（EfficientNet-LSTM、MobileNetV3 等多种架构），通过计算机视觉识别画面并自主执行导航、战斗、拾取等操作，支持 9/29/48/73 四种动作空间与多档输入分辨率。提供 Windows .exe 安装包、交互式 Launcher 仪表盘和 Python 脚本入口；仅支持 Windows 10/11，GPU 训练需另行安装 CUDA 版 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录制玩家操作并模仿其风格的训练流程（collect/train/test 三步）
- 支持 EfficientNet-LSTM、MobileNetV3 等多种网络架构与 4 种动作空间
- 交互式 Launcher 仪表盘，集成录制、训练、运行与 API key 配置
- 提供 Windows .exe 安装包，玩家无需编码即可使用

## 适用场景

- 在原神等 MMORPG 中自动完成采集与刷怪等重复任务
- 录制自己的游戏路线让模型学习后自动跑图
- 在低配设备上用 MobileNetV3 进行实时推理

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: **BOT-MMORPG-AI** is your personal gaming assistant that uses artificial intelligence to play your favorite MMORPG 
> L53: - 🎯 **Path Recognition**: Knows where to go using computer vision
> L336: The project uses **PyTorch 2.x** and supports multiple modern neural network architectures optimized for real-time

## 星数曲线

```mermaid
xychart-beta
    title "ruslanmv/BOT-MMORPG-AI 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 322 --> 331
    line [323, 324, 325, 326, 327, 328, 330, 329, 328, 329, 330, 330]
```

2026-11-24 323 → 2026-12-23 330（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `6ddc4cde0e23` · [字段定义](../../DATASET.md)*
