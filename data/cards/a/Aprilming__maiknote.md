# Aprilming/maiknote

⭐ 41 · Vue · GPL-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Aprilming/maiknote) · [官网](https://maiknote.91kfc.vip/) · 个人维护 · 中文 README

**macOS 原生 AI Markdown 悬浮便签应用**

基于 Tauri 2.x + Vue 3 的 macOS 原生便签应用：全局快捷键随叫随到，所见即所得编辑 Markdown，笔记以纯 .md 文件存放于 iCloud 目录实现多设备同步。编辑器为 Notion 风格块操作，提供文件夹树、收藏锁定、回收站、全局搜索、桌面笔记卡片与边缘面板；AI 部分提供右键改写（选中局部或整篇）、自定义助手与提示词、默认接 DeepSeek API、MCP 联网搜索。需 macOS 12+，开发需 Node.js 20+ 与 Rust 1.70+；许可仅限个人非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局快捷键唤起/隐藏，.md 文件存 iCloud 天然多设备同步
- 右键 AI 改写：选中文本局部改写，未选中则发整篇
- 自定义助手与提示词，默认接 DeepSeek API，支持 MCP 联网搜索
- 桌面笔记卡片与边缘贴边面板

## 适用场景

- 随叫随到地快速记录灵感草稿
- 在桌面上钉一张可勾选的待办笔记卡片
- 用 AI 改写优化笔记中的选中段落

## 场景标签

`知识库管理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: 全局快捷键随叫随到，所见即所得写 Markdown，笔记以纯 `.md` 文件落在 iCloud 目录里天然多设备同步，并内置 AI 改写与桌面笔记卡片。灵感来自 Antinote，在其基础上深度整合了 AI 能力。本项目完全通过
> L51: **AI 与集成** — 右键 AI 优化（选中即局部改写）；自定义助手与提示词，默认接 DeepSeek API；MCP 联网搜索；`/ip` 查出口 IP；内置 `maiknote-guide` Skill，一键软链到 Cla
> L47: **窗口与桌面** — 无边框悬浮窗 + 原生毛玻璃，透明度 / 置顶 / 层级可调；按显示器与 Space 记忆窗口位置；**桌面笔记卡片**（`Cmd+Shift+D`，可拖动缩放、勾选回写正文、三档图层）；**边缘面板**（

## 星数曲线

```mermaid
xychart-beta
    title "Aprilming/maiknote 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-18", "2026-12-29"]
    y-axis "stars" 40 --> 43
    line [42, 41, 41]
```

2026-11-30 42 → 2026-12-29 41（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `037163827eaa` · [字段定义](../../DATASET.md)*
