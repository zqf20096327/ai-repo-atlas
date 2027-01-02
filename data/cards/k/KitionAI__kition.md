# KitionAI/kition

⭐ 1,015 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**面向人与 AI agent 的开源桌面套件：16 个专业编辑器共用文件**

Kition Desktop 将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 图纸和 3D 场景共 16 个编辑器（kit）集成到一个桌面应用中，文件保存在本地文件夹。内置 agent 可在与用户相同的编辑器、相同的命令下操作打开的文档，支持直接编辑（可撤销）或先起草再合并两种模式；agent 通过 KHP 协议与编辑器通信，可接入自选模型服务商或 Kition 托管服务。提供 Apache-2.0 许可的桌面应用、SDK 与命令行工具，Linux 构建为实验性，当前为 beta。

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

- 16 个专业编辑器覆盖办公、设计、媒体与工程，支持 .psd/.xlsx/.docx/.dxf 等格式
- agent 与用户使用同一套命令编辑同一文档，步骤在 agent 面板可见
- KHP 开放协议：任何 MCP 客户端（Claude Code、Codex、Cursor）可不经应用使用全部编辑器
- 本地编辑无需账号，无活动追踪与广告

## 适用场景

- 让 agent 直接修改我正在编辑的 PSD 图层或 XLSX 公式
- 在 Cursor/Claude Code 中通过 kition CLI 操作各类文档格式
- 用一套桌面应用替代分散的办公、设计与媒体编辑工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L155: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.
> L167: - **Open source.** Kition Desktop, the sixteen kits and the Kition SDK are Apache-2.0.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 733 --> 1030
    line [757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828, 883, 913, 932, 897, 905, 916, 929, 933, 939, 949, 960, 966, 987, 995, 1006, 1006]
```

2026-12-04 757 → 2027-01-02 1,006（+249）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `ce25f14dc67b` · [字段定义](../../DATASET.md)*
