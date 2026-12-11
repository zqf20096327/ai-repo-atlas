# KitionAI/kition

⭐ 824 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**人与 AI agent 共用同一文件的多编辑器桌面套件**

一个桌面应用，内置 16 个专业编辑器（kit），覆盖办公、设计、媒体与工程四类文件：Markdown、表格、幻灯片、PDF、.psd 分层图、.dxf CAD 图、3D 场景等，文件保留原格式保存在本地文件夹。内置 AI agent 通过与人工相同的约 6,000 条命令直接编辑用户已有文件，逐步列出操作并在草稿副本中待用户合并或丢弃。agent 可接入用户自己的模型提供商；Claude Code、Codex、Cursor 等 MCP 客户端也可经 npm CLI 不经应用使用同一批编辑器。提供 SDK、KHP 开放协议与自托管团队版 Kition One。当前为 beta，Linux 版为实验性。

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

- 16 个编辑器直接打开并保存原格式文件（.docx/.xlsx/.psd/.dxf 等）
- AI agent 与用户运行同一套约 6,000 条编辑命令
- 逐步操作日志与草稿副本，合并前不覆盖用户改动
- KHP 开放协议，MCP 客户端（Claude Code/Codex/Cursor）可脱离应用使用 kits

## 适用场景

- 让 agent 修改现有 .psd/.docx/.xlsx 文件的指定部分而不破坏其余内容
- 人工与 AI 在同一文件上交替编辑
- 通过 SDK 把编辑器嵌入自己的产品并暴露给 AI agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L30: Kition is a desktop app where every file opens in a real editor: a Word document, a spreadsheet,
> L34: An AI agent works in the same editors. It does not hand you a new file to replace yours: it opens
> L152: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 618 --> 842
    line [636, 645, 647, 651, 657, 666, 674, 675, 677, 681, 686, 691, 701, 707, 713, 718, 729, 737, 750, 757, 764, 783, 796, 810, 824, 824]
```

2026-11-12 636 → 2026-12-11 824（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `6cf4f103870f` · [字段定义](../../DATASET.md)*
