# Denkocut/denkocut

⭐ 74 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Denkocut/denkocut) · [官网](https://denkocut.com) · 组织维护

**面向口播内容的本地视频编辑器，AI agent 可直接操作**

DenkoCut 是一款本地优先的开源视频编辑器，面向 talking-head 视频、播客与教程：以转写文本为时间线，按词级时间轴剪切停顿、口头禅与重复片段，并提供字幕、调色、声音处理与 16:9/9:16 导出。agent 通过 CLI 与 MCP 服务器驱动同一引擎，应用内内置 agent 可接入多种模型后端；每次改动附原因且可单独撤销，项目为可 diff 的 JSON。所有本地功能免费，付费计划提供托管 AI、审阅链接与分享。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 转写即时间线：按词级时间剪切，每次改动附原因并可单独撤销
- agent 通过 CLI 与 MCP 服务器驱动同一编辑引擎
- 本地转写支持 Whisper 或 Parakeet，本地优先、无上传无遥测
- 根据口述内容自动生成 B-roll 图形（标题、图表、代码、产品图等）

## 适用场景

- 把一堆口播原始素材快速剪成带字幕的成片
- 让 Claude Code 等 agent 通过 CLI/MCP 批量完成剪切与导出
- 本地处理敏感素材，不上传云端
- 制作 9:16 竖版带字幕的社交媒体视频

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  A free, open-source, local-first video editor for talking-head videos, podcasts and tutorials.
> L32: DenkoCut turns a folder of talking-head takes into a finished, captioned video. Say what you want in the chat or ed
> L40: - **One engine for people and agents:** the app, the CLI and MCP.

## 星数曲线

```mermaid
xychart-beta
    title "Denkocut/denkocut 星数(近 18 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 81
    line [3, 8, 9, 13, 14, 16, 36, 43, 48, 53, 55, 62, 66, 69, 68, 73, 74, 74]
```

2026-12-12 3 → 2027-01-02 74（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `70aca996a5ae` · [字段定义](../../DATASET.md)*
