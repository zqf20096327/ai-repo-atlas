# KitionAI/kition

⭐ 897 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**给用户与 AI agent 共同编辑文件的 16 合 1 开源桌面办公套件**

Kition Desktop 是一个开源桌面应用，把文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 与 3D 场景等 16 种编辑器（kit）集成在同一工作区。AI agent 通过 Kit Harness Protocol (KHP) 在同一文件上执行与编辑器相同的命令，用户可实时查看、撤销，或在 Draft 模式下审阅合并。支持接入自有模型提供商或使用其托管服务；Claude Code、Codex、Cursor 等 MCP 客户端也可通过 npm CLI 使用这些编辑器。提供 macOS/Windows 安装包，Linux 为实验性支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个专业编辑器（kit）覆盖办公、设计、媒体、工程四类格式
- AI agent 与用户在同一文件上运行相同命令，支持 Live/Draft 两种编辑模式
- 开放的 KHP 协议，任何 agent 或客户端可实现接入
- 本地编辑无需账号，无活动追踪与广告

## 适用场景

- 让 AI agent 直接修改我打开的 .psd/.xlsx/.docx 文件并保留原格式
- 通过 Claude Code 等 MCP 客户端调用这些编辑器处理文档
- 在无账号、本地保存文件的前提下进行办公与设计工作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L155: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.
> L167: - **Open source.** Kition Desktop, the sixteen kits and the Kition SDK are Apache-2.0.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 650 --> 957
    line [675, 677, 681, 686, 691, 701, 707, 713, 718, 729, 737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828, 883, 913, 932]
```

2026-11-20 675 → 2026-12-19 932（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8985426fce7e` · [字段定义](../../DATASET.md)*
