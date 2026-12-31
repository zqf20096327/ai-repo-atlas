# korisame/agy-ghost-prompt

⭐ 3 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/korisame/agy-ghost-prompt) · [官网](https://korisame.github.io/agy-ghost-prompt/) · 个人维护

**为 Google Antigravity 提供 Tab 接受式幽灵提示与多会话管理面板的 macOS 工具**

纯 Rust + AppKit 编写的 macOS 常驻工具，为 Google Antigravity 桌面应用补充原生体验：在输入框上方浮出 2-3 条排序后续提示（Tab 逐词/整条接受）、打字中的行内补全、零 AI 轮次的 Direct Action Chip 本地产物打开按钮，以及跨应用调度的多会话 Ghost Dock（最多 9 个会话）。通过官方 hooks 接入本地 agy CLI 的 2 槽预热进程池生成提示，学习数据与统计全部存本地。要求 macOS 13+、agy CLI 与辅助功能权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成 2-3 条排序后续提示，Tab/数字键快速插入或发送
- Multi-Chat Ghost Dock 全局面板管理最多 9 个就绪会话
- Direct Action Chip 零 AI 轮次检测并打开本地交付文件
- 100% 本地运行：无云端遥测，学习数据存于 ~/.cache

## 适用场景

- 在 Antigravity 中用 Tab 快速接受 AI 建议的后续提示词
- 从任意 macOS 应用切换并粘贴到多个 AI 会话
- 一键打开助手回复中提到的本地报告/演示文稿等文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Native macOS <code>Tab</code>-to-accept ghost follow-up prompts, multi-chat triage, and zero-turn file opening for 
> L67: - **2-3 ranked follow-ups + stacked 3-option popover**: generates up to 3 distinct next prompts in one `--json-sche
> L29: |Turns generated|`342`|Real daily conversations (`Stop` hook -> warm `agy` pool)|

## 星数曲线

```mermaid
xychart-beta
    title "korisame/agy-ghost-prompt 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6c23d86e26b5` · [字段定义](../../DATASET.md)*
