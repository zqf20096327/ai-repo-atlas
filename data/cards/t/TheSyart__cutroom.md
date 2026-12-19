# TheSyart/cutroom

⭐ 3 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/TheSyart/cutroom) · 个人维护 · 中文 README

**macOS 开源 AI 原生视频剪辑工作台，Agent 代写代剪**

面向 macOS 用户的视频剪辑工作台：导入口播或录屏后，通过对话指示 Agent 剪辑、写字幕、绘制动效，可选「完全权限」逐步确认或「完全托管」让 Agent 完成写稿、剪辑、审片与交付。支持多轨时间线、按幕查看成片结构、11 大系列 372 种动效风格。应用内通过 ACP 连接本机官方 CLI 同步模型，也可经 MCP 插件包（35 项工具 + 10 项技能）在外部 Agent 中操控同一工程；语音转字幕与生图配音需配置云端凭据。从源码启动，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式剪辑：逐步确认或完全托管写稿/剪辑/审片/交付
- 动效库含 11 大系列 372 种风格，支持自然语言绘制
- cutroom-mcp 插件包可在 Claude Code/Cursor 等 MCP 客户端操控同一工程
- 工程为文件夹结构（timeline.json + assets/），便于备份迁移

## 适用场景

- 把口播素材精剪成带字幕的成片
- 无素材直接生成动效科普短片
- 在外部 Agent 中剪辑同一个工程并实时回看演播

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Cutroom · AI 原生视频剪辑工作台
> L5: Cutroom 是 macOS 上的开源 **AI 原生视频剪辑工作台**，打开即直达剪辑画布，无开屏等待。导入口播或录屏，告诉 Agent 哪些内容值得保留；在场景画布回看剪口、字幕和动效，可以继续提修改，也可以让 Agent 完
> L12: 2. **告诉 Agent 怎么剪。** 在「设置 › ACP」连接本机官方 CLI（Claude Code、Codex、Antigravity 或 Grok）并同步模型，或在外部 Agent 中通过 MCP 直接操控同一工程。在

## 星数曲线

```mermaid
xychart-beta
    title "TheSyart/cutroom 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ec0f910f60ac` · [字段定义](../../DATASET.md)*
