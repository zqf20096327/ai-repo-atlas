# yhdmgf/AiVerse

⭐ 47 · Kotlin · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/yhdmgf/AiVerse) · [官网](https://aivapp.cn) · 个人维护 · 中文 README

**Android 上的通用 AI Coding Agent：手机内完成开发**

运行在 Android 上的 AI Coding Agent 应用，内置基于 Termux 与 PRoot 的 Alpine Linux 容器与终端，Agent 可读写文件、执行 Shell 命令、运行构建工具，也可切换远程 SSH 服务器作为执行后端。不内置模型、不绑定供应商，兼容 OpenAI / Anthropic / Gemini 三类协议并支持自定义供应商与多 Key 轮换；提供子代理并行、四种权限运行模式、检查点回滚、MCP 接入与插件系统。要求 Android 8.0+（arm64-v8a / x86_64），通过官网或 GitHub Releases 下载安装包使用。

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

- 内置 Alpine Linux 容器与多标签终端，本地完成写码、调试与构建
- 兼容 OpenAI / Anthropic / Gemini 协议，多 Key 自动轮换
- 支持远程 SSH 执行后端与 sshExec 等 AI 远程工具
- 插件系统可扩展 AI 工具、技能、供应商与 MCP 服务器

## 适用场景

- 没有电脑时在手机上让 AI Agent 写代码、调试并构建项目
- 把手机变成远程服务器的移动开发工作站
- 通过 MCP 与插件扩展定制个人 AI 开发环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: AiVerse 是运行在 Android 上的通用 AI Coding Agent，把一套完整的 Linux 开发环境装进手机：内置 Alpine Linux 容器与终端，AI Agent 能读写文件、执行 Shell 命令、运行
> L26: 上手无需任何准备：装上 App、在「AI 供应商」配好模型即可直接开发，不用电脑，也不用自己搭建环境。AiVerse 不内置模型、不绑定供应商，支持 OpenAI / Anthropic / Gemini 三类协议与自定义供应商，
> L44: - **协议兼容** — 兼容 OpenAI / Anthropic / Gemini 三类协议，内置多家官方预设，也支持自定义供应商，模型列表与单价可自定义

## 星数曲线

```mermaid
xychart-beta
    title "yhdmgf/AiVerse 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 17 --> 49
    line [19, 20, 22, 23, 24, 25, 26, 29, 32, 35, 38, 42, 45, 46, 47, 47]
```

2026-11-24 19 → 2026-12-23 47（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9d8eb224e2a9` · [字段定义](../../DATASET.md)*
