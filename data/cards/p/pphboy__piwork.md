# pphboy/piwork

⭐ 59 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/pphboy/piwork) · [官网](https://pphboy.github.io/piwork/) · 个人维护 · 中文 README

**面向开发者的可移植 AI 工作区：让 AI 构建并运行应用**

Piwork 将 AI 生成应用后的运行、集成、修改与分享整合到一个可移植的 AI 工作区。核心抽象是 Work，由 Harness（基于 Pi Agent SDK 的 agent 运行时，可经 Skills 和 Pi Packages 扩展）、Service（工作区内运行的应用）和 Workspace（会话、文件、数据与配置）组成。支持从想法出发让 AI 构建应用，或接入已有的开源 Web 应用；整个 Work 可导出为 .work 文件，在其他 Piwork 安装上导入并继续。提供 Windows/Linux 桌面启动器与 standalone Core/CLI（Linux amd64），当前为预览版本。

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

- Work 打包应用、环境、文件、数据与会话历史为 .work 可移植文件
- Harness 基于 Pi Agent SDK，可通过 Skills 和 Pi Packages 扩展
- 支持接入兼容的开源 Web 应用而非全部重建
- 提供 Windows/Linux 桌面启动器与 Linux native CLI

## 适用场景

- 描述想法让 AI 构建一个可运行的应用
- 把含环境与数据的完整工作区迁移到另一台机器继续
- 在 AI 辅助下持续给已有 Web 应用添加和修改功能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **Piwork brings all of this into one portable AI workspace.**
> L47: A **Work** is a self-contained AI workspace connecting three things:
> L49: - **Harness** — The AI agent runtime, built on Pi Agent SDK and extensible through Skills and Pi Packages.

## 星数曲线

```mermaid
xychart-beta
    title "pphboy/piwork 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 57 --> 62
    line [58, 61, 60, 59, 59]
```

2026-12-17 58 → 2026-12-26 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `0478212411b7` · [字段定义](../../DATASET.md)*
