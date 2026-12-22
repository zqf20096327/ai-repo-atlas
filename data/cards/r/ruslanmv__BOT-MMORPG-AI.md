# ruslanmv/BOT-MMORPG-AI

⭐ 330 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ruslanmv/BOT-MMORPG-AI) · [官网](https://ruslanmv.com/BOT-MMORPG-AI/) · 个人维护

**观看并学习你的操作、自动代玩 MMORPG/RPG 的 AI 助手**

以模仿学习为核心的游戏自动化工具：先录制玩家 10–15 分钟的真实操作，用 PyTorch 在录制数据上训练视觉模型（EfficientNet-LSTM、MobileNetV3、ResNet18-LSTM 等多种架构），运行时由模型实时读取屏幕画面并输出键盘/手柄动作，完成挂机刷资源、自动导航与战斗。面向玩家提供 Windows .exe 与图形化 Launcher（采集/训练/运行一键操作），开发者可从源码安装；仅支持 Windows 10/11，GPU 可缩短训练时间（30-60 分钟 vs 2-4 小时）。Launcher 需配置 Google Gemini API key。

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

- 录制玩家操作→训练→AI 自主代玩的完整流水线
- 多种神经网络架构与 9/29/48/73 动作空间配置，含手柄动作
- 图形化 Launcher 一键采集、训练、运行，卡住自动脱离
- 支持多档输入分辨率（480x270 至 1280x720）

## 适用场景

- 挂机时自动刷资源与升级
- 录制自己的路线让 AI 复现自动导航
- 在原神等支持游戏中自动战斗与下副本

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: **BOT-MMORPG-AI** is your personal gaming assistant that uses artificial intelligence to play your favorite MMORPG 
> L34: Unlike simple macro bots that just repeat actions, this AI **actually learns** how to play by watching you! It uses
> L232: This trains the neural network on your gameplay. Time depends on your hardware:

## 星数曲线

```mermaid
xychart-beta
    title "ruslanmv/BOT-MMORPG-AI 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 322 --> 331
    line [323, 324, 325, 326, 327, 328, 330, 329, 328, 329, 330, 330]
```

2026-11-23 323 → 2026-12-22 330（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e03651ec5b4f` · [字段定义](../../DATASET.md)*
