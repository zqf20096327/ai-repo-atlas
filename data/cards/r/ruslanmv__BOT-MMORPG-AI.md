# ruslanmv/BOT-MMORPG-AI

⭐ 335 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ruslanmv/BOT-MMORPG-AI) · [官网](https://ruslanmv.com/BOT-MMORPG-AI/) · 个人维护

**观看玩家操作并学习模仿的 MMORPG 游戏自动化 AI 助手**

基于 PyTorch 的游戏自动化工具：录制玩家 10-15 分钟操作作为数据集，训练视觉模型（提供 EfficientNet-LSTM、MobileNetV3、ResNet18-LSTM 等多种架构），随后由模型实时读取画面并输出键盘/手柄动作，实现自动采集、导航与战斗。面向普通玩家提供 .exe 安装包和图形化 Launcher，面向开发者提供源码与脚本；仅支持 Windows 10/11。训练时间依赖硬件，GPU 约 30-60 分钟，CPU 需 2-4 小时。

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

- 录制玩家操作→训练→代玩的完整流程，含图形化 Launcher 一键操作
- 支持 EfficientNet-LSTM、MobileNetV3 等多种网络架构与 4 种动作空间配置
- 基于计算机视觉的路径识别与卡死自动逃逸
- 提供 Releases .exe 安装包，无需编程即可使用

## 适用场景

- 挂机自动采集资源和刷级
- 录制自己的路线让 AI 自动跑图导航
- 在低配或高配机器上按 VRAM 选择不同模型架构

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: **BOT-MMORPG-AI** is your personal gaming assistant that uses artificial intelligence to play your favorite MMORPG 
> L53: - 🎯 **Path Recognition**: Knows where to go using computer vision
> L114: > Windows 10/11 only.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `28ab33b6991b` · [字段定义](../../DATASET.md)*
