# WeftCut/WeftCut

⭐ 418 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/WeftCut/WeftCut) · [官网](https://weftcut.com) · 组织维护 · 中文 README

**可被任意 MCP 客户端驱动的开源桌面视频编辑器**

WeftCut 是一款跨平台（Windows/macOS/Linux）的开源非编（NLE）桌面应用，内置 localhost MCP server，发布全套编辑工具（放置、裁剪、分割、关键帧、字幕、混音等），由外部 agent 通过 MCP 连接驱动时间线，编辑实时落盘且可逐步撤销。核心机制：编辑器本体为完整 NLE，智能在应用外（不捆绑模型权重）；提供 Agent view 审查面板、Tack 评论协作、Timeline diff 审核与批量回滚，以及可由 agent 用 HTML/CSS 编写的时间线图层（Motif）。语音/视觉本地引擎为可选下载。Electron + Rust 技术栈，从源码构建需 Node 24+、Rust 与 Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- localhost MCP server 暴露全套编辑工具，任意 MCP 客户端可驱动时间线
- Agent view + Tacks + Timeline diff 提供编辑审查与一键 Approve/Revert
- 完整 NLE 功能：A/B-roll 时间线、关键帧曲线、角色混音、硬件加速导出
- Motif：以纯时间函数渲染的代码图层，agent 可编写新叠加元素

## 适用场景

- 让编码 agent 直接在我正在观看的项目时间线上做剪辑
- 对访谈素材自动找停顿、打标记，人工审核后批量裁剪
- 用 agent 生成下三分之一字幕条、倒计时等动态叠加元素
- 多 agent 协作剪辑，按连接隔离会话并锁定撤销历史

## 场景标签

 · 领域:视频创作/桌面工具

## 证据(README 行号)

> L27: Most editors bolt AI on as a feature: a button that generates something, a sidebar that suggests a cut. WeftCut exp
> L29: None of that rides on a stripped-down editor. Everything an agent can reach, you can do by hand, in a full NLE: A/B
> L132: |**Agent surface**|MCP · streamable HTTP on localhost · stdio through the `weftcut` binary (Go, standard library o

## 星数曲线

```mermaid
xychart-beta
    title "WeftCut/WeftCut 星数(近 24 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 246 --> 433
    line [277, 283, 288, 293, 294, 296, 261, 323, 327, 332, 335, 338, 347, 363, 371, 376, 382, 383, 385, 392, 400, 402, 405, 418]
```

2026-10-28 277 → 2026-11-30 418（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `79fb77459401` · [字段定义](../../DATASET.md)*
