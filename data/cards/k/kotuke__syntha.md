# kotuke/syntha

⭐ 12 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kotuke/syntha) · [官网](https://kotuke.ru/syntha/en/) · 个人维护 · 中文 README

**macOS 菜单栏工具：管理本地 LLM 服务并接入编码 agent**

Syntha（前身为 Lumilo）是一款运行于 macOS 菜单栏的开源应用，用于在 Apple silicon 上管理 Splash 与 llama.cpp 两种推理引擎：一键启停本地服务器、从 Hugging Face 搜索下载模型、显示内存占用与生成速度等指标、通过 Homebrew 安装更新引擎。面向在 Mac 上本地运行语言模型并希望让编码 agent 连接本地服务器的用户。应用经 Developer ID 签名公证，MIT 许可，随 dmg 安装包分发。限制：仅支持 macOS Apple silicon，一次运行一个引擎，mlx-serve 与 oMLX 支持尚在计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键控制本地服务器，面板显示内存占用、tok/s、首 token 延迟与最近 20 请求图表
- 从 Hugging Face 搜索下载模型，显示变体大小并判断是否放得进内存
- 一键在终端打开 Claude Code、Codex、OpenCode 或 Pi 并指向本地服务器
- 空闲自动卸载/重载模型权重，服务器仅监听本机并需 API key

## 适用场景

- 在 Mac 菜单栏管理和监控本地 LLM 服务
- 让 Claude Code 等编码 agent 连接本地模型服务器
- 下载并对比 Hugging Face 上不同大小的模型变体

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run local language models from your Mac’s menu bar.**
> L18: Syntha (formerly Lumilo) manages Splash
> L24: Switch engines in Settings. Syntha runs one engine at a time and can

## 星数曲线

```mermaid
xychart-beta
    title "kotuke/syntha 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-21", "2026-12-26"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-17 11 → 2026-12-26 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fa510936ac9a` · [字段定义](../../DATASET.md)*
