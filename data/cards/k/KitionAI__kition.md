# KitionAI/kition

⭐ 932 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**给人和 AI agent 共用的 16 合 1 桌面专业编辑器套件**

开源桌面应用，将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 图纸与 3D 场景等 16 个编辑器（kit）集成于一个应用，文件保存在本地文件夹。内置 AI agent 与用户在相同文件上工作：每个 kit 向 agent 声明可执行命令，agent 调用与编辑器相同的命令修改文档，提供 Live（直接编辑可撤销）与 Draft（先审阅再合并）两种模式。通过开放协议 KHP 接入，Claude Code、Codex、Cursor 等 MCP 客户端可不经本应用使用同一批 kit；模型可接入自有 provider 或用其托管服务（按用量付费）。当前为 beta，Linux 构建标记实验性。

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

- 16 个编辑器覆盖办公、设计、媒体与工程，支持 .psd/.xlsx/.docx/.dxf 等格式读写
- agent 与编辑器调用同一套命令编辑同一文件，编辑过程在 agent 面板可见
- Live/Draft 两种 agent 编辑模式，Draft 支持审阅后合并或丢弃
- 开放协议 KHP，MCP 客户端（Claude Code/Codex/Cursor）可不装应用直接使用 kit

## 适用场景

- 让 AI 直接修改我打开的 .psd/.xlsx/.docx 文件并保留原格式保存
- 本地离线编辑文档、表格、CAD 等文件而无需账号
- 把 kit 编辑器嵌入自己的网页产品（SDK）
- 用自己的模型 provider 驱动文件编辑，不产生托管费用

## 场景标签

 · 领域:办公/创意桌面软件

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L33: An AI agent works in the same editors. Ask it to update a chart, rewrite a clause or move a
> L155: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ac9dd59ba8b7` · [字段定义](../../DATASET.md)*
