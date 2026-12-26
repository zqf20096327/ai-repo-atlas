# AiPersonacademy/capcut-mcp

⭐ 17 · TypeScript · MIT · 推送 2026-09-18 · [GitHub](https://github.com/AiPersonacademy/capcut-mcp) · [官网](https://github.com/AiPersonacademy/capcut-mcp#readme) · 个人维护 · 中文 README

**用 MCP 让 AI 客户端程序化编辑 CapCut/剪映草稿的服务器**

面向 CapCut Desktop 与剪映专业版的 MCP 服务器与 Agent Skills，提供 24 个原子编辑工具：直接读写 CapCut 原生 draft_content.json AST，支持多轨时间线构建、Quad Ease 关键帧、SRT 字幕导入、 viral 字幕样式，并经 FFmpeg 生成无头预览 MP4。用户通过 Claude Desktop、Cursor、Google Antigravity、Cline、Windsurf 等 MCP 客户端配置接入。支持 Windows 与 macOS，通过 npm 安装或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个原子编辑工具，覆盖项目、多轨时间线、变换、变速、音频、字幕与关键帧
- 直接读写 CapCut draft_content.json AST，无需 GUI 自动化，编辑在后台运行
- 内置 viral 排版引擎（Style 6 Glow Pop、Style 7 Hero Typography 等预校准样式）
- 经 FFmpeg 无头生成代理预览 MP4，并附带 Agent Skills 编辑手册（skills/capcut/SKILL.md）

## 适用场景

- 让 AI 客户端按剪辑 playbook 自动剪短视频：裁剪空气、加字幕、打关键帧
- 批量构建多轨时间线项目（A-roll、B-roll、背景音乐闪避、音效）
- 将标准 SRT 文件导入为剪映原生文本图层
- 不打开 CapCut GUI 即可生成预览 MP4 检查时间线效果

## 场景标签

`图像视频处理` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L12: > **Enterprise-grade Model Context Protocol (MCP) server & Agent Skills for CapCut Desktop & JianYing Pro (剪映)**.
> L13: > Programmatic video editing, multi-track timeline construction, Quad Ease keyframing, and viral typography for **C
> L45: - 🎬 **24 Atomic Video Editing Tools**: Complete programmatic control over projects, multi-track timelines, transfor

## 星数曲线

```mermaid
xychart-beta
    title "AiPersonacademy/capcut-mcp 星数(近 11 点)"
    x-axis ["2026-10-23", "2026-11-02", "2026-11-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 18
    line [3, 4, 3, 10, 11, 12, 13, 14, 15, 17, 17]
```

2026-10-23 3 → 2026-12-26 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c7481979823e` · [字段定义](../../DATASET.md)*
