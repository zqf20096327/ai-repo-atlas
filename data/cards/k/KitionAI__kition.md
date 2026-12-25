# KitionAI/kition

⭐ 939 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**人与 AI agent 共同编辑 16 类专业文件的桌面套件**

开源桌面应用，将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 图纸与 3D 场景等 16 种编辑器（kit）集成到一个应用中，文件保存在本地文件夹。内置 AI agent 通过 Kit Harness Protocol (KHP) 调用与编辑器相同的命令修改文档，支持直接编辑或草稿审阅两种模式；也可通过 npm 安装的 CLI 让 Claude Code、Codex、Cursor 等 MCP 客户端连接这些编辑器。提供 macOS/Windows 安装包，Linux 为实验性；可接入自选模型供应商或使用其付费托管服务。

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

- 16 种编辑器覆盖办公、设计、媒体与工程四类文件格式
- agent 与人使用相同命令编辑同一文件，操作步骤可在面板查看
- Kit Harness Protocol (KHP) 开放协议，任何 agent 或文件类型可实现
- 本地编辑无需账号，无活动跟踪与广告

## 适用场景

- 让 AI agent 修改我正在编辑的 .psd 分层、.xlsx 公式或 .docx 样式并保留原格式
- 在 Claude Code/Cursor 里通过 CLI 操作这些编辑器生成文件
- 把编辑器嵌入自己的产品页面做文档/表格能力

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L155: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.
> L182: - **KHP, the Kit Harness Protocol**, is how an agent talks to an editor: observe, act, verify,

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 678 --> 962
    line [701, 707, 713, 718, 729, 737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828, 883, 913, 932, 897, 905, 916, 929, 933, 939]
```

2026-11-26 701 → 2026-12-25 939（+238）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a2d9ea06ab29` · [字段定义](../../DATASET.md)*
