# PascalCorpsman/fpc_atomic

⭐ 63 · Pascal · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/PascalCorpsman/fpc_atomic) · 个人维护

**开源重实现的 Atomic Bomberman 网络对战游戏（含 AI 对手）**

用 Free Pascal 重写的 Atomic Bomberman（1997）游戏引擎，目标是让游戏通过 TCP/IP 进行网络多人对战，而非逐项复刻原版功能。默认不附带原版图形与音频资源，用户可用启动器从自己的游戏 CD 提取资产，或在无 CD 时生成四种风格的替代素材集。提供 Windows/Linux 启动器与图形化更新、安装流程；对战在托管网络房间中进行，AI 对手可用于网络对局，不支持单人模式。自述 AI 实现是规则式 agent，不使用学习或神经网络，并提供模板支持自行编写 AI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TCP/IP 网络多人对战（替代原版 IPX 协议）
- 提供启动器，可从 CD 提取原版资产或生成四种风格的替代素材集
- 内置 AI 对手可加入托管网络对局，提供 Pascal/C 模板供自行实现
- 通过 SDL2 支持手柄

## 适用场景

- 在局域网或互联网上组织 Bomberman 多人对战
- 无原版游戏 CD 时生成素材游玩
- 基于模板编写自己的对战 AI

## 场景标签

 · 领域:游戏/娱乐

## 证据(README 行号)

> L9: FPC Atomic is an open-source reimplementation of the Atomic Bomberman (1997) game engine focused on network multipla
> L140: The AI that is delivered with this repository is more a try than a real AI, and to be correct in words it's a agen
> L89: - Implementation in TCP (instead of slow IPX)

## 星数曲线

```mermaid
xychart-beta
    title "PascalCorpsman/fpc_atomic 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-22", "2026-12-06"]
    y-axis "stars" 59 --> 64
    line [60, 62, 63, 63]
```

2026-11-06 60 → 2026-12-06 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7c3a7e03c247` · [字段定义](../../DATASET.md)*
