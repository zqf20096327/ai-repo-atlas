# FuJacob/cotabby

⭐ 1,173 · Swift · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/FuJacob/cotabby) · [官网](https://cotabby.app) · 个人维护

**macOS 全局本地 AI 输入自动补全工具**

开源的 macOS 输入自动补全应用：在几乎所有文本框中以灰色内联建议呈现补全，按 Tab 逐词接受。提供三种引擎：macOS 26+ 自带的 Apple Intelligence、下载后完全本地运行的 GGUF 小模型（基于 llama.cpp），以及可自配端点的 OpenAI 兼容引擎（可指向本地 Ollama）。内置 4 个尺寸不同的模型可选，也支持放入任意 GGUF 自定义模型。默认引擎无需账号、无遥测，密码等安全输入框中自动停止生成。安装提供 Homebrew cask 与 DMG 手动下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三种引擎可选：Apple Intelligence、本地 GGUF 开源模型、自配 OpenAI 兼容端点
- 内置 4 个模型（0.8–5.0 GB），菜单栏直接下载，支持自带任意 GGUF 模型
- emoji 补全、/ 内联宏（数学/单位/汇率换算）、一键纠错
- 默认引擎完全本地生成，无账号、无遥测、不写键入内容到磁盘

## 适用场景

- 在任意 Mac 应用中获得本地输入补全而不上传文本
- 低配 Mac 上用 nano 模型获得快速建议
- 把补全端点指向局域网内自建的推理服务

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  Open-source, local-first AI autocomplete for macOS.
> L31: Cotabby adds AI autocomplete to almost any text field on your Mac. As you type, a gray suggestion appears inline ne
> L88: Under the hood, the Open Source engine runs local GGUF *base* models in-process through llama.cpp (via CotabbyInfer

## 星数曲线

```mermaid
xychart-beta
    title "FuJacob/cotabby 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 1127 --> 1177
    line [1131, 1132, 1134, 1137, 1140, 1144, 1145, 1148, 1155, 1153, 1152, 1157, 1160, 1161, 1163, 1162, 1163, 1164, 1166, 1167, 1168, 1173]
```

2026-12-01 1,131 → 2026-12-30 1,173（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `99c2133a42ba` · [字段定义](../../DATASET.md)*
