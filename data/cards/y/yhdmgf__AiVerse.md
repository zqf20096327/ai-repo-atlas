# yhdmgf/AiVerse

⭐ 47 · Kotlin · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/yhdmgf/AiVerse) · [官网](https://aivapp.cn) · 个人维护 · 中文 README

**安卓上的 AI Coding Agent，内置 Linux 环境写代码**

运行在 Android 上的通用 AI Coding Agent 应用：内置基于 Termux 与 PRoot 的 Alpine Linux 容器与终端，AI Agent 可读写文件、执行 Shell 命令、运行构建工具，也可改用远程 SSH 服务器作为执行后端。不内置模型、不绑定供应商，需用户自行配置 OpenAI/Anthropic/Gemini 协议的模型与密钥。提供子代理并行、检查点回滚、MCP 扩展、插件系统与 Zip 包安装（或商店安装）。要求 Android 8.0+，提供 arm64/x86_64/universal 三种 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Alpine Linux 容器（Termux+PRoot）与多标签终端，支持远程 SSH 执行后端
- AI Agent 工具集：文件读写、Shell 执行、浏览器操作、图片识别、后台子代理并行
- 兼容 OpenAI/Anthropic/Gemini 三类协议，支持多 Key 轮换与自定义供应商
- MCP 协议接入与 zip 插件系统，可扩展工具、技能与供应商

## 适用场景

- 在手机上完成写代码、调试到构建的开发流程
- 把远程服务器项目当作移动工作站管理
- 通过插件和 MCP 给 AI 扩展自定义工具
- 多供应商模型密钥的统一管理与用量统计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L30: AiVerse 是运行在 Android 上的通用 AI Coding Agent，把一套完整的 Linux 开发环境装进手机：内置 Alpine Linux 容器与终端，AI Agent 能读写文件、执行 Shell 命令、运行
> L32: 上手无需任何准备：装上 App、在「AI 供应商」配好模型即可直接开发，不用电脑，也不用自己搭建环境。AiVerse 不内置模型、不绑定供应商，支持 OpenAI / Anthropic / Gemini 三类协议与自定义供应商，

## 星数曲线

```mermaid
xychart-beta
    title "yhdmgf/AiVerse 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 18 --> 49
    line [20, 22, 23, 24, 25, 26, 29, 32, 35, 38, 42, 45, 46, 47, 47]
```

2026-11-25 20 → 2026-12-24 47（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `38aabfa9a7a6` · [字段定义](../../DATASET.md)*
