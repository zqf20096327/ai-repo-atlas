# WeftCut/WeftCut

⭐ 856 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/WeftCut/WeftCut) · [官网](https://weftcut.com) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 驱动时间线的开源视频编辑器**

基于 Electron 的跨平台非线编（NLE）应用，内置本地 MCP server，将剪辑、关键帧、字幕、混音、导出等全部工具暴露给外部 agent（Claude/Codex/Cursor 等 MCP 客户端），编辑结果实时落到时间线并进入撤销历史，支持 diff 审阅、一键通过/回滚与 Tack 标注沟通。自身不捆绑 AI 模型，依赖用户已有的 agent；提供 Motif 代码化动效引擎与 A/B Roll 视图，功能上也可纯手动使用。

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

- 本地 MCP server 暴露全部剪辑工具，agent 编辑直接落到时间线
- Changes/Timeline diff 审阅与一键 Approve all / Revert all，含 checkpoint 恢复
- Motif 动效以 HTML/CSS/SVG/WebGL 代码编写，逐帧确定性渲染
- 字幕转写支持本机 whisper.cpp/FunASR 或云端提供商

## 适用场景

- 用对话指令完成去停顿、加字幕、混音、导出等剪辑流程
- agent 批量标注候选剪辑点后人工逐条审阅
- 由编码 agent 编写自定义下三分之一条等动效 overlay

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L24: Most editors bolt AI on as a generate button or a sidebar. WeftCut hands your agent the editor itself: a local MCP 
> L6:  Connect Claude, Codex, Cursor or any MCP client, and every edit lands on your timeline during playback. Code render
> L159: WeftCut is licensed under the MIT License. Packaged installers bundle FFmpeg binaries under their own licenses (LG

## 星数曲线

```mermaid
xychart-beta
    title "WeftCut/WeftCut 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 375 --> 899
    line [418, 421, 436, 444, 491, 536, 567, 598, 671, 678, 691, 698, 712, 725, 761, 791, 795, 800, 806, 817, 827, 837, 840, 842, 850, 856, 856]
```

2026-11-30 418 → 2026-12-29 856（+438）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `278546212ae1` · [字段定义](../../DATASET.md)*
