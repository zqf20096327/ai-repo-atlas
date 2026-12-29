# qualixar/antigravity-studio

⭐ 5 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/qualixar/antigravity-studio) · [官网](https://qualixar.com) · 组织维护 · 中文 README

**为 AI agent 提供影视/品牌片制作编排的 MCP 服务器**

一个以 MCP 服务器形式提供的影视与品牌片制作编排工具：将用户的 agent（Google Antigravity、Gemini 应用、Claude Code、Codex 或任意 MCP 客户端）接入 Google Flow、Flow Music、Genie、Stitch、NotebookLM 等工具，本地用 FFmpeg 与 HyperFrames 渲染、混音、母带处理。核心机制是 7 道可靠性门禁：对每个产物做哈希存证、机械检查，不合格即拒绝标记完成；Director Mode 默认逐步暂停等待人工审批（审批绑定 SHA-256），Autopilot 则端到端运行。提供 CLI、uvx 快速试用与多平台安装器。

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

- 单个 MCP 服务器编排 Google Flow/Flow Music/Genie/Stitch/NotebookLM 多个创作工具
- 7 道 fail-closed 可靠性门禁，产物以 SHA-256 存证，agent 不自评
- Director Mode 逐步人工审批 + Autopilot 端到端两种模式
- FFmpeg 随包捆绑，本地完成渲染、混音与 -14 LUFS 母带

## 适用场景

- 用一句话生成 60 秒品牌广告片或多角色短电影
- 制作英文+印地双语对白的多角色电影（最多 30 个镜头）
- 批量产出 YouTube Shorts / Instagram Reels（1080×1920@60fps）
- 为 agent 工作流增加逐镜头的失败检测与人审关卡

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  The verified AI film, movie and Shorts studio for Google Antigravity, the Gemini app, Claude Code and Codex.
> L6:  One MCP server drives Google Flow, Flow Music, Genie, Stitch and NotebookLM, renders locally with FFmpeg and HyperF
> L33: hashes every artifact, and checks the result mechanically. This is AI Reliability Engineering applied to film:

## 星数曲线

```mermaid
xychart-beta
    title "qualixar/antigravity-studio 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-19", "2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-05 3 → 2026-12-29 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `72c54f5827e1` · [字段定义](../../DATASET.md)*
