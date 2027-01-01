# azazo1/balatro

⭐ 10 · Lua · 推送 2026-10-14 · [GitHub](https://github.com/azazo1/balatro) · 个人维护 · 中文 README

**Balatro 多平台重打包工具，附 Rust 规则引擎与 AI 自动游玩**

面向学习游戏代码与研究多平台打包的 Balatro 实验项目：从 Windows 版游戏资源重打包出 macOS/Android/Windows 产物，支持带 mod 版本；用 Rust 重写不依赖图形的规则引擎，可存快照、回滚、批量跑局，并以与真游戏逐步对拍作验收；提供 WASM 的 Web 在线调试台、Python 绑定、录像回放，带 mod 版本内置 HTTP 接口供 AI 自动打牌；游戏内直连大模型的内置 agent 尚在开发。Android 打包需 Android SDK build-tools 与 JDK 17。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 规则引擎：不依赖图形，支持快照、回滚与批量对局
- Web 调试台以 WASM 在浏览器运行引擎，可配置种子与回溯历史
- 带 mod 版本内置 HTTP 接口，支持 AI 自动打牌、决策消息与按局录像
- 跨平台重打包（macOS app/APK/Windows 免安装版），存档三平台互通

## 适用场景

- 在 macOS/Android/Windows 上运行 Balatro 并跨平台迁移存档
- 用 Rust 引擎批量跑局做规则验证与回归对拍
- 接入 AI agent 自动游玩并录制对局回放

## 场景标签

 · 领域:游戏工具/游戏工程

## 证据(README 行号)

> L3: 围绕 Balatro 的实验项目: 移植到 macOS, Android, Windows 三个平台, 用 Rust 重写游戏规则引擎,
> L38: **AI 自动玩**: 带 mod 的版本内置了 HTTP 接口, 可以让 AI 在游戏里自动打牌, 还能在游戏内显示决策
> L48: 游戏内直接连大模型的内置 AI 还在开发, 设计见 内置 agent, 它的流式网络库

## 星数曲线

```mermaid
xychart-beta
    title "azazo1/balatro 星数(近 8 点)"
    x-axis ["2026-10-18", "2026-10-24", "2026-10-26", "2026-11-02", "2026-11-06", "2026-11-08", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 11
    line [5, 6, 7, 8, 6, 8, 10, 10]
```

2026-10-18 5 → 2027-01-01 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `01e1e73234ce` · [字段定义](../../DATASET.md)*
