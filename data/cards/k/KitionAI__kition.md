# KitionAI/kition

⭐ 796 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**AI 代理与人共用同一编辑器的桌面文件编辑套件（16 种编辑器）**

Kition 是一款开源桌面应用，内置 16 种专业编辑器（kit），覆盖文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 与 3D 场景等格式。其机制是：AI 代理与用户调用同一套约 6,000 条编辑命令，直接打开并修改用户的原始文件，保留原有格式与内部结构；代理逐步骤列出操作，支持草稿审阅后合并或丢弃。文件以普通文件形式保存在本地文件夹，不上传服务器。桌面端可下载安装，另有 SDK、CLI 与 Kition One 团队版等产品线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 代理与用户运行同一约 6,000 条命令，直接编辑原始文件而非生成新文件
- 代理逐步列出操作，支持草稿审阅、合并或丢弃，不覆盖用户改动
- 通过 Kit Harness Protocol（KHP）开放协议接入 Claude Code、Codex、Cursor 等 MCP 客户端
- 无使用数据收集、无广告；托管 AI 为可选付费项，自带模型提供商则免费

## 适用场景

- 让 AI 代理直接修改我的 .psd/.xlsx/.docx 文件而不破坏原有图层、公式和样式
- 用一套桌面应用处理文档、表格、图像、CAD 与 3D 等多种格式文件
- 把 Kition 的编辑器通过 SDK 嵌入自己的产品
- 在 Claude Code 或 Cursor 中通过 MCP 协议调用这 16 种编辑器

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L152: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.
> L164: - **Open source.** Kition Desktop, the sixteen kits and the Kition SDK are Apache-2.0.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 491 --> 823
    line [518, 612, 628, 631, 636, 645, 647, 651, 657, 666, 674, 675, 677, 681, 686, 691, 701, 707, 713, 718, 729, 737, 750, 757, 764, 783, 796]
```

2026-11-07 518 → 2026-12-07 796（+278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e1f5c9a9ff59` · [字段定义](../../DATASET.md)*
