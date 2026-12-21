# edwarddn/dinosaur-edward-game

⭐ 19 · Java · MIT · 推送 2026-11-26 · [GitHub](https://github.com/edwarddn/dinosaur-edward-game) · 个人维护

**Java 版 Chrome 恐龙跑酷游戏，内置遗传算法训练的神经网络对手**

基于 Java 25 开发的 Chrome 恐龙游戏复刻，物理与渲染引擎从零实现，未依赖外部游戏引擎。除常规单人模式外，提供两种 AI 模式：与神经网络驱动的恐龙对战，或启动训练模式由遗传算法迭代训练该网络，训练结束后权重可保存供后续使用。通过 Maven Wrapper 编译运行，官方发布 macOS/Windows/Linux 多种安装包（deb/rpm/Arch/dmg/exe/Flatpak）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 神经网络+遗传算法的训练模式，权重可保存复用
- 与 AI 网络对战的游戏模式
- 游戏引擎从零实现，仅用 Spring Boot/Lombok 辅助构建
- 发布 deb/rpm/Arch/dmg/exe/tar.gz/Flatpak 多平台安装包

## 适用场景

- 想和 AI 控制的恐龙对跑酷比赛
- 运行训练模式观察遗传算法迭代过程
- 在 Linux/macOS/Windows 上安装一个开源恐龙跑酷游戏

## 场景标签

 · 领域:游戏/AI 实验

## 证据(README 行号)

> L7: Dinosaur Edward Game is a game based on the popular Chrome dinosaur game, developed in Java 25.
> L34: - Features an artificial intelligence based on a neural network trained by a genetic algorithm.
> L45: 1. After starting the game, select the "Play versus Artificial Intelligence" option in the main menu.
> L52: 1. After starting the game, select the "Train the Artificial Intelligence" option in the main menu.

## 星数曲线

```mermaid
xychart-beta
    title "edwarddn/dinosaur-edward-game 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-22 19 → 2026-12-21 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `537e2657a100` · [字段定义](../../DATASET.md)*
