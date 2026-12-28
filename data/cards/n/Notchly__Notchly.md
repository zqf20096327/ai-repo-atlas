# Notchly/Notchly

⭐ 64 · Swift · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Notchly/Notchly) · [官网](https://notchly.xyz) · 组织维护

**把 MacBook 刘海变成控制面板的 macOS 应用，带 Codex AI 通知**

基于 SwiftUI 的原生 macOS 应用（要求 macOS 14.6+），将笔记本刘海区域扩展为交互空间：提供 Spotify/Apple Music 音乐控制、电池与充电指示、锁屏控制、专注动画、滑动手势与多显示器行为。AI 部分为 Codex 任务通知：通过本地 hook 追踪任务状态、审批请求与完成提醒，事件记录写入本地 jsonl 文件，不保存提示词与响应。通过 DMG 安装，也可用 Xcode 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 刘海区域显示 Codex 任务运行时长、审批请求与完成提醒
- 本地 hook 仅记录状态与会话标识，不收集个人数据
- Spotify/Apple Music 音乐控制与锁屏支持
- 提供 DMG 安装包与 Xcode 源码构建

## 适用场景

- 在刘海区域快速控制音乐与查看电池状态
- 让 Codex 任务审批请求常驻可见，避免错过
- 多任务会话时查看活跃任务数量与耗时

## 场景标签

 · 领域:桌面工具/系统增强

## 证据(README 行号)

> L38: **Notchly** is a lightweight native macOS app that turns the MacBook notch into a compact control surface.
> L40: It adds music controls, battery status, lock screen support, focus animations, gestures, smooth transitions, and Co
> L59: While the island is closed, **Codex running** shows the elapsed time since the oldest active task started. When mul

## 星数曲线

```mermaid
xychart-beta
    title "Notchly/Notchly 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 58 --> 65
    line [59, 60, 61, 62, 63, 64, 64]
```

2026-11-29 59 → 2026-12-28 64（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b45f675c9846` · [字段定义](../../DATASET.md)*
