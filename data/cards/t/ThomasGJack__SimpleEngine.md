# ThomasGJack/SimpleEngine

⭐ 3 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ThomasGJack/SimpleEngine) · [官网](https://se.simplegames.fr) · 个人维护

**面向游戏开发者的免费开源 2D/3D Rust 游戏引擎，带 AI 助手**

用 Rust 编写的 2D 与 3D 游戏引擎，面向专业人士、爱好者与新手。在编辑器中用 Luau 脚本开发，或向通过 MCP 接入的 AI 助手描述需求来构建；AI 与编辑器共用同一套命令（700+ MCP 工具），AI 部分为可选功能。支持大世界渲染、实时全局光照、材质物理模拟、服务器权威的多人联机、热重载脚本，项目以 JSON/TOML 存储。提供 Windows/Linux 安装包，也可从源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 提供超过 700 个工具，AI 助手可构建场景、编写脚本、运行测试
- 编辑器、AI 与脚本共用命令层，游戏状态存于 ECS，脚本可热重载
- 支持 2D 像素艺术、大世界（虚拟化几何/光线追踪/程序生成地形）、车辆与材质物理模拟
- GPL v3 + 游戏例外许可，声明游戏作品无需分成

## 适用场景

- 在编辑器中从模板起步制作 2D 平台或 3D 冒险游戏
- 让 AI 助手代为搭建场景并编写 Luau 脚本
- 制作服务器权威的多人在线游戏
- 开发需要物理材质模拟与程序生成世界的开放世界游戏

## 场景标签

 · 领域:游戏开发/引擎

## 证据(README 行号)

> L10: **SimpleEngine est un moteur de jeu 2D et 3D, libre et gratuit, écrit en Rust.** On y crée un jeu dans un éditeur, 
> L25:  L Travailler avec une IA. Plus de 700 outils MCP lui permettent de construire une scène, d'écrire un script, de re
> L83: L'éditeur, l'IA et les scripts passent par les mêmes commandes ; ce que font l'éditeur et l'IA s'annule avec Ctrl+Z

## 星数曲线

```mermaid
xychart-beta
    title "ThomasGJack/SimpleEngine 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c1490d6800c8` · [字段定义](../../DATASET.md)*
