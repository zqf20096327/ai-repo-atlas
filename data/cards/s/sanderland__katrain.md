# sanderland/katrain

⭐ 2,592 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/sanderland/katrain) · 个人维护

**借助 KataGo AI 分析与反馈训练围棋水平的桌面工具**

KaTrain 是一个围棋分析与对弈训练工具，接入 KataGo 引擎提供 AI 反馈：复盘找出失分最多的着法、与多种弱化版 AI 对弈并获得即时错误标记、自动生成聚焦错误的 SGF 复盘。程序内置 Windows/Linux/macOS 可用的 KataGo 二进制与默认模型，可在应用内下载替换模型与引擎版本（含支持多 GPU 的配置说明）。界面使用 Kivy，提供 10 种语言，含教学对局模式与详细分析面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 着法即时反馈：用颜色与圆点大小标示失分幅度及是否被惩罚
- 多种内置 AI 对手（全强度 KataGo、定级 Bot、Human-like/历史职业等）
- 分析面板支持候选着法评估、领域选择、死活题框选、连续分析
- 内置 KataGo 引擎与模型，应用内下载更换模型/引擎版本

## 适用场景

- 复盘自己的对局，找出失分最多的坏棋
- 与不同棋力、不同风格的 AI 对弈练习
- 做死活题和定式研究时借助引擎分析
- 生成带错误标注的 SGF 给学生讲解

## 场景标签

 · 领域:游戏/体育训练

## 证据(README 行号)

> L9: KaTrain is a tool for analyzing games and playing go with AI feedback from KataGo:
> L42: * Alternatively use `pipx install katrain` to install the latest version from PyPI on any 64-bit OS in an isolated 
> L91:  * **KataGo** is full KataGo, above professional level. The analysis and feedback given is always based on this ful

## 星数曲线

```mermaid
xychart-beta
    title "sanderland/katrain 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2559 --> 2595
    line [2562, 2563, 2564, 2565, 2566, 2565, 2566, 2568, 2571, 2573, 2575, 2577, 2578, 2579, 2580, 2581, 2585, 2586, 2590, 2591, 2592, 2592]
```

2026-12-04 2,562 → 2027-01-02 2,592（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6d8815d81581` · [字段定义](../../DATASET.md)*
