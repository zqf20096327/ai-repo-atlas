# pphboy/piwork

⭐ 60 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/pphboy/piwork) · [官网](https://pphboy.github.io/piwork/) · 个人维护 · 中文 README

**可移植的 AI 工作区：让 AI 构建、运行并演进应用**

Piwork 将应用构建、运行、修改与分享整合进一个可移植的 AI 工作区。其核心单元 Work 是自包含工作区，由三部分组成：Harness（基于 Pi Agent SDK 的 AI agent 运行时，可通过 Skills 与 Pi Packages 扩展）、Service（工作区内运行的应用）和 Workspace（对话、文件、数据、环境与配置）。用户可从想法出发让 AI 构建应用，也可接入已有开源 Web 应用，随时将整个 Work 导出为 .work 文件在另一台安装上继续。当前为 preview 阶段，提供 Windows/Linux 桌面启动器与 Linux amd64 的独立 Core 及原生 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Work = Harness + Service + Workspace，将应用、环境、文件、数据与对话打包在一起
- 整个 Work 可导出为 .work 文件并在其他安装间迁移续用
- AI agent 运行时基于 Pi Agent SDK，可通过 Skills 与 Pi Packages 扩展
- 支持接入已有开源 Web 应用而非全部重建

## 适用场景

- 用自然语言描述想法，让 AI 直接生成可运行的应用
- 在 AI 协助下为已有 Web 应用添加功能或修改现有功能
- 把含环境与数据的工作打包分享给他人继续使用
- 在服务器部署 Core 并通过浏览器远程访问

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: Start from an idea or bring an existing web application. Let AI build, operate, and modify applications inside a Wo
> L49: - **Harness** — The AI agent runtime, built on Pi Agent SDK and extensible through Skills and Pi Packages.
> L59: Download the Piwork desktop launcher for Windows or Linux from the official downloads page. Follow the Quick Start 

## 星数曲线

```mermaid
xychart-beta
    title "pphboy/piwork 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 57 --> 62
    line [58, 61, 60, 59, 60, 60]
```

2026-12-17 58 → 2027-01-01 60（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `1fd6b3a68f9d` · [字段定义](../../DATASET.md)*
