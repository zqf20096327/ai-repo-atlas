# KitionAI/kition

⭐ 987 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**16 个专业编辑器合一的开源桌面套件，人与 AI agent 共同编辑**

Kition Desktop 将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 与 3D 场景等 16 种编辑器（kit）合并到一个桌面应用中，文件保存在本地文件夹。内置 AI agent 通过 Kit Harness Protocol（KHP）调用与编辑器相同的命令操作同一文档，支持直接编辑或先出草稿再合并两种模式；Claude Code、Codex、Cursor 等 MCP 客户端也可通过 @kition/cli 在应用外使用这些编辑器。Apache-2.0 协议，beta 阶段，Linux 为实验性支持。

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
- agent 与用户运行同一套编辑器命令，步骤可在面板查看
- KHP/KCA/KDM 三层架构，协议开放可由第三方实现
- 提供 SDK 与命令行（npx @kition/cli）嵌入或无窗口运行编辑器

## 适用场景

- 让 AI agent 修改我正在编辑的 psd 图层或 xlsx 公式
- 在 Claude Code 或 Cursor 里通过 MCP 操作本地文档
- 在开源套件中完成排版、表格、幻灯片与 CAD 绘图工作

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L155: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.
> L167: - **Open source.** Kition Desktop, the sixteen kits and the Kition SDK are Apache-2.0.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 704 --> 1012
    line [729, 737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828, 883, 913, 932, 897, 905, 916, 929, 933, 939, 949, 960, 966, 987]
```

2026-12-01 729 → 2026-12-30 987（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `680ceff2b1ea` · [字段定义](../../DATASET.md)*
