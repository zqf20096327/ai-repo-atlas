# KitionAI/kition

⭐ 913 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**面向 AI agent 的开源 16 编辑器桌面套件**

Kition Desktop 是一个桌面应用，将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 与 3D 场景等 16 个编辑器（kit）集成于一体，文件保存在本地文件夹。内置 agent 通过 KHP 协议调用与编辑器相同的命令操作打开的文档，支持 Live（直接编辑）与 Draft（先审阅后合并）两种模式；也可通过 MCP 接入 Claude Code、Codex、Cursor 等外部客户端。提供 macOS/Windows 安装包，Linux 为实验性；托管 AI 为可选付费项。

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

- 16 个编辑器覆盖办公、设计、媒体、工程四类文件格式
- agent 通过 KHP 协议运行与编辑器相同的命令，操作同一文件
- Live/Draft 两种 agent 编辑模式，可撤销或审阅合并
- 提供 CLI（@kition/cli）、SDK 与 Apache-2.0 开放协议

## 适用场景

- 让 AI agent 修改我打开的 .psd/.xlsx/.docx 文件并保留原格式
- 没有安装桌面端时用 Claude Code 等客户端操作同样的编辑器
- 本地离线编辑文档，不登录账号

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L30: Kition Desktop brings documents, spreadsheets, slides, PDFs, layered images, video timelines,
> L155: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 651 --> 936
    line [674, 675, 677, 681, 686, 691, 701, 707, 713, 718, 729, 737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828, 883, 913]
```

2026-11-19 674 → 2026-12-18 913（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d477b0403c9b` · [字段定义](../../DATASET.md)*
