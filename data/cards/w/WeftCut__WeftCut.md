# WeftCut/WeftCut

⭐ 567 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/WeftCut/WeftCut) · [官网](https://weftcut.com) · 个人维护 · 中文 README

**可由 AI agent 通过 MCP 驱动的开源视频编辑器**

面向 macOS、Windows、Linux 的开源非线编（NLE）桌面应用：内置本地 MCP 服务器，将剪切、关键帧、字幕、混音、导出等编辑工具暴露给任意 MCP 客户端，agent 的编辑以时间线 diff 呈现，可一键全部批准或回滚；Tacks 机制支持在时间线区间上与 agent 留言交互。不捆绑任何 AI 模型，需用户自备 agent；也可完全手动编辑。Motif 功能让 agent 编写 HTML/CSS/SVG/WebGL 动效叠加层，逐帧确定性渲染。提供安装包与源码构建两条路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 MCP 服务器暴露全部编辑工具（stdio 与 localhost HTTP，bearer token 认证）
- 时间线 diff 与 Changes 面板：逐项审阅 agent 增删改，一键 Approve/Revert
- Motif 代码动效：agent 写 HTML/CSS/SVG/WebGL，逐帧确定性渲染
- 字幕转写支持本机 whisper.cpp、FunASR 或云端提供商，可导入 SRT/VTT/ASS

## 适用场景

- 用对话指令让 agent 完成粗剪、去气口、配乐调整等剪辑操作
- 审阅 agent 的每条时间线改动后统一批准或回滚
- 让 agent 为镜头编写下三分之一字幕条等动效叠加
- 离线本机转写生成字幕并按角色混音

## 场景标签

 · 领域:视频创作工具

## 证据(README 行号)

> L24: Most editors bolt AI on as a generate button or a sidebar. WeftCut hands your agent the editor itself: a local MCP 
> L109: |**Agent surface**|MCP · streamable HTTP on localhost · stdio through the `weftcut` binary (Go, standard library o

## 星数曲线

```mermaid
xychart-beta
    title "WeftCut/WeftCut 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 231 --> 597
    line [261, 323, 327, 332, 335, 338, 347, 363, 371, 376, 382, 383, 385, 392, 400, 402, 405, 418, 421, 436, 444, 491, 536, 567]
```

2026-11-07 261 → 2026-12-07 567（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5320735ecc17` · [字段定义](../../DATASET.md)*
