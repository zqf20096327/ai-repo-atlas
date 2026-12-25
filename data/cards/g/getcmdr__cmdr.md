# getcmdr/cmdr

⭐ 303 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/getcmdr/cmdr) · [官网](https://getcmdr.com) · 个人维护

**macOS 双栏键盘文件管理器，AI 功能完全可选**

用 Rust + Tauri（前端 Svelte + TypeScript）编写的 macOS 双栏文件管理器，主打键盘驱动操作：Tab 切换面板、F5-F8 完成复制/移动/建目录/删除。AI 为可选且默认关闭：开启后提供自然语言搜索与智能选择（本地运行），智能重命名与自动整理在开发中；本地与云端 AI 均需主动开启，文件数据默认不出本机。个人使用免费，商用需购买许可；源码在发布 3 年后转为 AGPL-3.0。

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

- 键盘驱动的双栏布局，支持常见文件操作快捷键
- 可选的自然语言搜索与智能选择（默认关闭）
- 隐私优先：本地与云端 AI 均为 opt-in，数据默认不离开 Mac
- 提供 Homebrew Cask 与 DMG（Apple silicon/Intel/universal）安装

## 适用场景

- 在 macOS 上用键盘完成日常文件复制、移动、重命名
- 喜欢 Total Commander 双栏工作流的迁移用户
- 希望用自然语言搜索和选取文件的 Mac 用户

## 场景标签

 · 领域:桌面工具/文件管理

## 证据(README 行号)

> L6: An extremely fast, keyboard-driven two-pane file manager for macOS, written in Rust. Source-available, free for pers
> L25: Then there is AI. With LLMs, some really cool features became possible that never were. I'm experimenting with addi
> L29: opt-in, so no files or other data leave your Mac unless you choose to.

## 星数曲线

```mermaid
xychart-beta
    title "getcmdr/cmdr 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 132 --> 318
    line [147, 152, 195, 208, 212, 222, 232, 239, 242, 244, 246, 248, 259, 268, 273, 280, 284, 285, 288, 291, 290, 291, 294, 297, 298, 303]
```

2026-11-26 147 → 2026-12-25 303（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b24f4deb7892` · [字段定义](../../DATASET.md)*
