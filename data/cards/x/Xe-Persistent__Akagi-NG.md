# Xe-Persistent/Akagi-NG

⭐ 89 · TypeScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/Xe-Persistent/Akagi-NG) · 个人维护

**面向日本麻将玩家的实时局势分析与出牌建议助手**

基于 Electron + React + Rust 推理引擎的立直麻将 AI 助手，通过内置浏览器或 MITM 代理模式截取雀魂对局数据，实时提供手牌分析与 AI 出牌建议，支持四人与三人麻将及修罗之战模式。内置 4p/3p 模型并支持 MJOT 在线推理，HUD 半透明叠加显示于游戏画面。提供 Releases 安装包，也可从源码构建（需 Node.js 24、npm 与 Rust 工具链）。声明仅供教育研究用途，使用第三方辅助工具可能导致账号封禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时手牌分析与 AI 出牌建议，支持立直后 Lookahead 推荐
- 内置浏览器与 MITM 外部代理两种工作模式
- Rust 原生推理引擎经 Node-API 集成
- HUD 半透明叠加显示，支持中/日/英多语言

## 适用场景

- 在雀魂对局中获得实时出牌建议辅助练习
- 研究立直麻将 AI 的决策模型与牌效率
- 用 mock 模式检查 HUD 推荐展示效果

## 场景标签

`AI 助手` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L34: It is an AI-powered assistant designed for Japanese Mahjong (Riichi Mahjong), aimed at providing real-time situatio
> L39: - **Ultimate Inference Performance**: Deeply integrate with the high-speed Rust inference engine, providing full-sp
> L57:  - Real-time hand analysis and AI discard recommendations

## 星数曲线

```mermaid
xychart-beta
    title "Xe-Persistent/Akagi-NG 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 81 --> 90
    line [82, 83, 82, 83, 84, 86, 85, 86, 87, 89, 89]
```

2026-11-13 82 → 2026-12-12 89（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0f8314428fc4` · [字段定义](../../DATASET.md)*
