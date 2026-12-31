# KitionAI/kition

⭐ 995 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**给个人与 AI agent 共同使用的 16 合 1 开源桌面编辑套件**

Kition Desktop 将 16 个专业编辑器（笔记、表格、文档、幻灯片、PDF、分层图像、视频时间线、CAD、3D 场景等）集成在一个桌面应用中，文件保存在本地文件夹。内置 AI agent 与用户在同一文件上执行相同命令，支持直接编辑或先草稿后合并两种模式；agent 通过 KHP 协议访问各 kit，每个 kit 声明可执行命令。亦可不经本应用，由 Claude Code、Codex、Cursor 等 MCP 客户端通过 npm 安装的 CLI 使用这些编辑器。提供 Kition SDK 供第三方嵌入。当前为 beta，Linux 版为实验性。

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

- 16 个编辑器覆盖办公、设计、媒体与工程文件格式（docx/xlsx/psd/dxf 等）
- AI agent 与用户通过相同命令编辑同一文档，操作步骤可见、可撤销
- 开放 KHP 协议，任何 MCP 客户端或自建 agent 均可接入
- Kition SDK 免费无 key，可将编辑器嵌入网页或无窗口运行

## 适用场景

- 在桌面端用 AI agent 修改我打开的 psd/xlsx/docx 文件
- 让 Cursor 或 Claude Code 直接操作我的表格与幻灯片
- 把这套编辑器嵌入我自己的 Web 产品里

## 场景标签

 · 领域:办公/创意/工程编辑工具

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L155: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.
> L167: - **Open source.** Kition Desktop, the sixteen kits and the Kition SDK are Apache-2.0.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 712 --> 1020
    line [737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828, 883, 913, 932, 897, 905, 916, 929, 933, 939, 949, 960, 966, 987, 995]
```

2026-12-02 737 → 2026-12-31 995（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d6a7ba2bcb56` · [字段定义](../../DATASET.md)*
