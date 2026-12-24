# KitionAI/kition

⭐ 933 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**内嵌 AI agent 的开源桌面专业套件：人与 AI 编辑同一批文件**

一个免费开源（Apache-2.0）的桌面应用，将 16 个专业编辑器（kit）整合到同一工作区，覆盖文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 与 3D 场景等格式。内置 agent 在同一编辑器中执行命令并修改打开的文件，用户可撤销或以草稿模式审核其改动。agent 通过开放协议 KHP（observe/act/verify/recover）访问各 kit；也支持外部 MCP 客户端（Claude Code、Codex、Cursor）不经应用直接使用这些编辑器。模型可接入自有 provider 或使用官方托管服务。当前为 beta，Linux 为实验性支持。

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

- 16 个编辑器（office/设计/媒体/工程）合并为一个桌面应用，各 kit 独立仓库
- agent 与用户通过相同命令编辑同一文件，改动逐步可见、可撤销
- 开放协议 KHP + KCA + KDM 三层架构，agent 与编辑器解耦
- npm 包 @kition/cli 可让外部 MCP 客户端直接调用各编辑器

## 适用场景

- 让 AI agent 帮我改 .psd 图层、.xlsx 公式或 .docx 样式，我继续人工编辑
- 不用 Kition 桌面端，用 Cursor/Claude Code 通过命令行直接操作这些文件格式
- 本地离线编辑各类文档、表格、演示、CAD 图纸，不依赖账号

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L30: Kition Desktop brings documents, spreadsheets, slides, PDFs, layered images, video timelines,
> L155: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 667 --> 957
    line [691, 701, 707, 713, 718, 729, 737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828, 883, 913, 932, 897, 905, 916, 929, 933]
```

2026-11-25 691 → 2026-12-24 933（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3580c8669ad8` · [字段定义](../../DATASET.md)*
