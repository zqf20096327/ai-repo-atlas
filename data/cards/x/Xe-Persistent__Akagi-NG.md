# Xe-Persistent/Akagi-NG

⭐ 89 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Xe-Persistent/Akagi-NG) · 个人维护

**日本麻将在线对局的实时 AI 局势分析与出牌建议助手**

基于 Electron + React + Rust 推理引擎的立直麻将辅助桌面应用，为在线麻将游戏提供实时手牌分析、AI 出牌建议、立直后推演与吃碰杠操作提示。支持四人/三人麻将与修罗之戦模式，提供内置浏览器模式（默认）与 MITM 外部代理模式两种数据接入方式。通过 Releases 下载各平台安装包运行，Windows/macOS/Linux 均有构建；也可按源码构建指南自行编译，需 Node.js 24 与 Rust 1.88+。README 明确声明仅供教育与研究用途，使用第三方辅助工具可能违反游戏服务条款，风险自担。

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

- 实时手牌分析与 AI 出牌建议，含立直后最优出牌推演
- Rust 原生推理引擎经 Node-API 集成，内置 4p/3p 模型并支持 MJOT 在线推理
- 内置浏览器模式（Electron 专属 Chromium 实例，零配置）与 MITM 外部代理模式
- 界面支持简体中文/繁体中文/日语/英语四种语言

## 适用场景

- 在雀魂对局中获得实时出牌建议与局面分析
- 以 MITM 代理方式配合系统浏览器或 Steam 客户端对局使用
- 通过 dev:mock 模式离线查看推荐结果形态与状态指示

## 场景标签

 · 领域:游戏/AI 辅助工具

## 证据(README 行号)

> L34: It is an AI-powered assistant designed for Japanese Mahjong (Riichi Mahjong), aimed at providing real-time situatio
> L57:  - Real-time hand analysis and AI discard recommendations
> L63: - 🤖 **AI Models**

## 星数曲线

```mermaid
xychart-beta
    title "Xe-Persistent/Akagi-NG 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-22"]
    y-axis "stars" 81 --> 90
    line [82, 83, 84, 86, 85, 86, 87, 89, 89]
```

2026-11-23 82 → 2026-12-22 89（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b2932454caa5` · [字段定义](../../DATASET.md)*
