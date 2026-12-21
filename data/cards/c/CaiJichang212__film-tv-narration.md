# CaiJichang212/film-tv-narration

⭐ 3 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/CaiJichang212/film-tv-narration) · 个人维护 · 中文 README

**Antigravity 影视解说插件：视频到解说视频全自动管线**

面向 Antigravity 平台的影视解说插件，从本地电影/剧集视频（可选字幕）出发，自动完成字幕同步校准、剧情解析、标题封面包装、解说文案创作、分片打点、渲染前后跨模型视觉质检，最终输出成片并可导出剪映草稿。媒体处理采用纯 FFmpeg 管线，模型固定使用 Gemini 4 系列并按任务路由，TTS 提供 Edge TTS 零配置默认及 MiMo、豆包、IndexTTS 等 12 种引擎可选。许可为 PolyForm Noncommercial，禁止商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 阶段端到端流水线，含 3 个人工检查点
- 渲染前+后双视觉质检门禁，FAIL 硬阻断重渲
- 12 种 TTS 引擎，默认零配置 Edge TTS
- 剪映草稿导出与 --auto-bottom-bar 字幕底部栏

## 适用场景

- 把本地电影视频做成 800 字 B 站风格中文解说视频
- 批量对剧集目录做字幕同步体检和帧率校准
- 解说成片后导出剪映草稿继续精剪

## 场景标签

`AI 写作` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L4:  面向 Antigravity 的全独立端到端影视解说插件 · 零主仓库依赖 · Gemini 4 全链路多模态视觉质检 · 纯 FFmpeg 工业级管线
> L25: > **一句话定位**：只需丢入本地电影或剧集视频（可选字幕），即可在 Antigravity 内全自动完成**字幕同步体检与帧率漂移校准 → 剧情深度解析 → 爆款标题/封面包装前置 → 解说文案创作 → 多分片精准打点 → 渲
> L30: - **🧠 固定 Gemini 4 全链路路由（默认排除 Claude / Carbon）**：原生使用 Antigravity Gemini 4 系列模型与内置 `search_web`，视觉质检由 `slice-verify`

## 星数曲线

```mermaid
xychart-beta
    title "CaiJichang212/film-tv-narration 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a8495d70c416` · [字段定义](../../DATASET.md)*
