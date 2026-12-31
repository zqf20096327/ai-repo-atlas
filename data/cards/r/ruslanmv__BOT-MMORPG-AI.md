# ruslanmv/BOT-MMORPG-AI

⭐ 335 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ruslanmv/BOT-MMORPG-AI) · [官网](https://ruslanmv.com/BOT-MMORPG-AI/) · 个人维护

**让 AI 观察并模仿你的操作，自动玩 MMORPG/RPG 游戏的助手**

通过录制玩家游戏操作（屏幕画面与输入）构建数据集，用 PyTorch 训练视觉模型（EfficientNet-LSTM、MobileNetV3 等多种架构），训练后的模型实时读取屏幕画面预测按键动作，驱动角色自动采集、移动、战斗。提供 Windows .exe 与图形化 Launcher（基于 Eel），支持手柄、4 种动作空间与多档分辨率。仅支持 Windows 10/11；另需 Python 3.10+、Rust 从源码构建开发者版。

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

- 录制-训练-运行三步流程，支持 .exe 一键安装
- 多种网络架构可选（EfficientNet-LSTM/MobileNetV3/ResNet18-LSTM 等）
- 4 种动作空间（9/29/48/73 动作）覆盖键盘与手柄
- 图形化 Launcher 管理录制、训练与运行

## 适用场景

- 在 Genshin Impact 等游戏中自动完成重复的资源采集
- 录制自己的路线后让 AI 自动跑图导航
- 在挂机时段让 AI 代打重复任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: **BOT-MMORPG-AI** is your personal gaming assistant that uses artificial intelligence to play your favorite MMORPG 
> L344: |**EfficientNet-LSTM**|~5M|Yes|~8ms|Best accuracy with temporal awareness|
> L365: **Recommended**: Use `efficientnet_lstm` for all MMORPGs — it delivers the best accuracy with temporal awareness a

## 星数曲线

```mermaid
xychart-beta
    title "ruslanmv/BOT-MMORPG-AI 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 326 --> 336
    line [327, 328, 330, 329, 328, 329, 330, 331, 332, 335, 335]
```

2026-12-02 327 → 2026-12-31 335（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `7816bf71daa6` · [字段定义](../../DATASET.md)*
