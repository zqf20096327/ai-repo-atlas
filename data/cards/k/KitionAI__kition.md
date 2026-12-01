# KitionAI/kition

⭐ 729 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护 · 中文 README

**面向专业用户的桌面工作区：16 种文件编辑器供人和 AI agent 共同编辑**

Kition 是一个桌面工作区应用，每类文件由对应的 kit 编辑器打开，覆盖视频、动效、表格、Word/PPT/PDF、CAD、3D 等 16 种文件。AI agent 通过 Kit Harness Protocol 调用与用户相同的 kit 命令读写文件，可在草稿中工作并经用户审查后落盘。桌面版目前尚未发布安装包，需从源码运行；agent 侧可不经应用、通过 npm 安装的 `kition` CLI 以 MCP 服务器形式接入。项目标注为 beta，提示备份工作区。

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

- 16 种 kit 编辑器覆盖媒体/办公/设计/工程四类文件
- agent 与用户使用同一套 kit 命令编辑文件，改动可见
- 草稿机制：基于过期内容的写入会被拒绝
- kition CLI 以 MCP 服务器形式供 Claude Code/Codex/Cursor 等客户端使用

## 适用场景

- 在桌面应用中让 AI agent 代为编辑视频、表格、文档等文件
- 通过 MCP 在 Claude Code/Cursor 中直接操作工作区文件
- 用工作区脚本批量编辑打开的文档

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L35: Kition is a desktop workspace where every file opens in a real editor, and an AI agent works on
> L93: Claude Code, Codex, Cursor and any other MCP client can use the kits without the app, through
> L111: Desktop builds of Kition 0.1.1 for macOS, Windows and Linux will be published on

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 497 --> 750
    line [541, 547, 551, 560, 568, 518, 612, 628, 631, 636, 645, 647, 651, 657, 666, 674, 675, 677, 681, 686, 691, 701, 707, 713, 718, 729, 729]
```

2026-10-29 541 → 2026-12-01 729（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e1b4675fdde3` · [字段定义](../../DATASET.md)*
