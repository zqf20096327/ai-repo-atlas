# KitionAI/kition

⭐ 831 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**让人与 AI agent 在同一文件上协作编辑的 16 合 1 桌面编辑套件**

Kition Desktop 是一个开源桌面应用，将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 与 3D 场景等 16 种编辑器（kit）集成于一个应用，文件保存在本地文件夹。内置 AI agent 通过 Kit Harness Protocol（KHP）读取编辑器可执行命令清单，以与人相同的命令直接编辑打开的文档，支持 Live（直接编辑可撤销）与 Draft（先审后合并）两种模式；也可通过 npm 安装的 @kition/cli 让 Claude Code、Codex、Cursor 等 MCP 客户端在应用外使用同一批编辑器。提供 macOS/Windows 安装包，Linux 为实验性，当前为 beta。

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
- agent 与用户通过相同命令编辑同一文档，步骤在 agent 面板可见
- 开放协议 KHP，任何 agent 或文件类型可实现接入
- 提供 SDK 将编辑器嵌入网页，CLI 按需安装 kits

## 适用场景

- 让 AI agent 直接修改我打开的 .psd/.xlsx/.docx 文件并保留原格式保存
- 用 Claude Code/Cursor 等 MCP 客户端在无界面环境下操作文档编辑
- 本地无账号使用办公与设计编辑器，不上传使用数据

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L33: An AI agent works in the same editors. Ask it to update a chart, rewrite a clause or move a
> L146: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 633 --> 849
    line [651, 657, 666, 674, 675, 677, 681, 686, 691, 701, 707, 713, 718, 729, 737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831]
```

2026-11-15 651 → 2026-12-14 831（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `10064345b6a7` · [字段定义](../../DATASET.md)*
