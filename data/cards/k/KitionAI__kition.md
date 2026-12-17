# KitionAI/kition

⭐ 883 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**面向个人与 AI agent 的开源多编辑器桌面套件（16 个编辑器）**

Kition Desktop 将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 与 3D 场景等 16 个编辑器（kit）集成到一个桌面应用中，文件保存在本地文件夹。内置 AI agent 通过 Kit Harness Protocol（KHP）与编辑器通信，运行与用户相同的命令编辑同一份文档，支持 Live（直接编辑、可撤销）与 Draft（先审阅再合并）两种模式；也可通过 `@kition/cli` 让 Claude Code、Codex、Cursor 等 MCP 客户端在应用外使用这些编辑器。模型可自备或使用 Kition 托管服务（按用量付费）。提供 macOS/Windows 安装包，Linux 为实验性构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 个编辑器覆盖办公、设计、媒体与工程四类文件格式（.docx/.xlsx/.psd/.dxf 等）
- agent 通过开放协议 KHP 执行与编辑器相同的命令，操作过程可在面板查看
- Live/Draft 两种 agent 编辑模式，Draft 支持审阅后合并或丢弃
- 提供 Kition SDK 与 CLI，可在外部产品或 MCP 客户端中复用编辑器

## 适用场景

- 在本地一个应用里编辑文档、表格、图像、CAD 等多种格式文件
- 让 AI agent 帮忙改图表、重写条款或调整图层，同时自己继续编辑
- 把 Claude Code、Cursor 等 MCP 客户端接入同一套编辑器能力
- 通过 SDK 在自己的网页产品中嵌入这些编辑器

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L146: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.
> L158: - **Open source.** Kition Desktop, the sixteen kits and the Kition SDK are Apache-2.0.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 645 --> 904
    line [666, 674, 675, 677, 681, 686, 691, 701, 707, 713, 718, 729, 737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828, 883]
```

2026-11-18 666 → 2026-12-17 883（+217）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `986d481fb60e` · [字段定义](../../DATASET.md)*
