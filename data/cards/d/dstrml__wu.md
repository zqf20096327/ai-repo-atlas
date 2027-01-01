# dstrml/wu

⭐ 972 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/dstrml/wu) · [官网](https://wu.dstrml.org) · 个人维护 · 中文 README

**内置编码 agent 的 Rust 原生代码编辑器（Zed 分支）**

Wu 是用 Rust 编写的原生代码编辑器，无 Electron/webview，GPU 渲染，内存占用低于 VS Code 与 Zed（README 附基准链接）。核心功能是在编辑器内集成 Claude Code、Codex、OpenCode、Antigravity 四个编码 agent，无需账号与遥测。macOS/Linux 提供一键安装脚本与 Homebrew，Windows 提供安装包；源码构建方式与 Zed 相同。GPL-3.0-or-later 许可，含标记的 Apache-2.0 组件。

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

- Rust 原生实现，GPU 渲染，无 Electron 或 webview
- 内置支持 Claude Code、Codex、OpenCode、Antigravity 四个编码 agent
- 无账号与遥测，README 声明不发送使用数据
- 提供 macOS/Linux 一键安装脚本、Homebrew 与 Windows 安装包

## 适用场景

- 在同一个工作区里编辑代码并调用编码 agent
- 在无遥测、无账号要求的环境下使用代码编辑器
- 在 macOS/Linux/Windows 多平台安装原生编辑器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Wu is a fast, native code editor written in Rust, with a clean, modern design and coding agents built in. The name c
> L15: - 👾 **Coding agents included.** Built-in support for Claude Code, Codex, OpenCode, and Antigravity.

## 星数曲线

```mermaid
xychart-beta
    title "dstrml/wu 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 857 --> 982
    line [867, 874, 882, 883, 887, 891, 893, 896, 900, 910, 916, 917, 918, 923, 929, 934, 939, 942, 943, 945, 952, 955, 956, 967, 970, 972]
```

2026-12-03 867 → 2027-01-01 972（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e56c15f7d055` · [字段定义](../../DATASET.md)*
