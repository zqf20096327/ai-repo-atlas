# dreamsartificial648-sketch/Oasis-Game-Trainer

⭐ 10 · Python · 推送 2026-10-17 · [GitHub](https://github.com/dreamsartificial648-sketch/Oasis-Game-Trainer) · [官网]([oasis-game-trainer-visual-guide.pdf](https://github.com/user-attachments/files/33606544/oasis-game-trainer-visual-guide.pdf)) · 个人维护

**从单张游戏截图加载训练模型生成可交互游戏世界画面**

该应用加载用户在别处（如 Kaggle）训练好的 Action Flow 游戏世界模型，从一张起始截图出发，根据用户按键操作逐帧生成后续游戏画面，形成可交互的视觉世界。提供 Python 桌面程序（.bat 启动），支持 ZIP/文件夹导入模型，格式 v4 录制可区分方向键与 WASD 并捕获鼠标及多组按键；零输入场景默认保持动画。不连接游戏服务器，不还原游戏逻辑、多人、物品或持久地图；模型需与截图来自同一游戏和视觉风格，建议使用 CUDA NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从单张截图和键盘/鼠标操作生成后续游戏画面
- 导入 Kaggle 训练的 Action Flow 模型（ZIP 或文件夹）
- v4 格式录制覆盖方向键/WASD、三键鼠标及多组修饰键
- 零输入场景可保持动画（对手、UI、粒子效果）

## 适用场景

- 加载自己训练的游戏动作模型回放式游玩生成世界
- 用同游戏截图作为起点探索模型生成的画面
- 测试不同操作输入下模型生成画面的变化

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: This app lets you explore a generated, action-conditioned game world from one starting screenshot. It is intended fo
> L50: This generates the next view from the current image and the selected controls. It is an interactive visual world mo

## 星数曲线

```mermaid
xychart-beta
    title "dreamsartificial648-sketch/Oasis-Game-Trainer 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6bb72e1db6af` · [字段定义](../../DATASET.md)*
