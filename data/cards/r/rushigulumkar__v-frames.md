# rushigulumkar/v-frames

⭐ 8 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/rushigulumkar/v-frames) · [官网](https://rushigulumkar.pages.dev/work/v-frames/) · 个人维护

**给视频创作者用自然语言驱动本地时间线剪辑的开源 AI 视频编辑器**

基于 Rust 服务器（端口 3013）与 Next.js 前端（端口 3012）构建的本地优先视频编辑应用，通过 MCP 工具把 AI agent 接入真实视频编辑引擎：分析素材、检索镜头、生成剪辑计划、编辑时间线、添加字幕、生成语音与音效。关键机制包括 121 个技能领域、人工审批计划后才执行剪辑、仅人工可导出、撤销与导出前文件检查；偏好学习存于本地 taste.json。README 自述项目处于早期未完成状态，部分服务（带 key 的服务、实拍素材、多数显卡导出）尚未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- AI agent 覆盖 121 个剪辑技能领域，通过 MCP 工具直接操作时间线
- 人工审批计划后才执行剪辑，仅人工可导出，支持撤销与导出检查
- 本地运行文字转语音、字幕转写与文字生成音乐/音效（可选）
- 本地优先：项目、密钥与素材均存于本机 data/ 目录

## 适用场景

- 用自然语言指令剪辑已有素材并逐条审批 AI 的剪辑计划
- 为短视频自动生成逐词高亮字幕与配音
- 本地离线生成背景音乐与音效
- 通过 MCP 把自有 AI 工具接入剪辑时间线

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **An AI video editor that understands your footage, plans your edits, and edits a real video timeline from natural l
> L5: V-Frames is a local-first, open-source AI video editing application built with Rust, Next.js, and MCP. It connects A
> L117: - The AI's edits wait until a person approves its plan, and only a person can export.

## 星数曲线

```mermaid
xychart-beta
    title "rushigulumkar/v-frames 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-27 6 → 2027-01-02 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6dd353ee553f` · [字段定义](../../DATASET.md)*
