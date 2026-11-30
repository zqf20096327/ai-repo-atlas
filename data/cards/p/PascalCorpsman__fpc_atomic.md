# PascalCorpsman/fpc_atomic

⭐ 63 · Pascal · NOASSERTION · 推送 2026-11-21 · [GitHub](https://github.com/PascalCorpsman/fpc_atomic) · 个人维护

**Atomic Bomberman 的开源多人重制游戏，含自定义 AI**

用 Free Pascal 实现的 Atomic Bomberman（1997）多人对战重制版，专注网络对战，以 TCP/IP 协议栈替代原版 IPX，支持手柄（SDL2）。仓库不含任何原版美术与音效，需从合法购买的游戏光盘提取素材，或使用安装时随机生成的四套免费素材集。通过 atomic_launcher 下载更新与运行；单机模式未实现，仅网络开始/加入、设置等功能可用。自带 AI 为规则式 agent，不学习、不使用神经网络，提供 Pascal/C 模板供用户编写自定义 AI 并在运行时加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TCP/IP 网络对战，多人联机为核心玩法
- 无需光盘可生成四套随机素材（Flat/Pixel/Retro/Soft）
- 提供 Pascal 与 C 模板编写自定义 AI，支持运行时加载
- SDL2 手柄支持与 shader 渲染

## 适用场景

- 与朋友进行局域网/联机 Bomberman 对战
- 研究游戏 AI agent 的编写模板与接口
- 向经典 1997 年游戏复刻项目贡献代码

## 场景标签

 · 领域:游戏/娱乐

## 证据(README 行号)

> L9: FPC Atomic is an open-source multiplayer recreation inspired by the gameplay and netplay feeling of Atomic Bomberman
> L112: The AI that is delivered with this repository is more a try than a real AI, and to be correct in words it's a agen

## 星数曲线

```mermaid
xychart-beta
    title "PascalCorpsman/fpc_atomic 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-22", "2026-11-30"]
    y-axis "stars" 59 --> 64
    line [60, 61, 62, 60, 62, 63, 63]
```

2026-10-28 60 → 2026-11-30 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bb3315aaf1a0` · [字段定义](../../DATASET.md)*
