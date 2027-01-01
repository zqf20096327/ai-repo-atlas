# dean9703111/auto-edit-workspace

⭐ 118 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dean9703111/auto-edit-workspace) · [官网](https://deanlin.net/auto-edit-workspace/) · 个人维护 · 中文 README

**给口播/教学影片创作者：用白话文指挥 AI Agent 自动剪片**

免开源的工作区形态工具，专剪单人讲解类影片（教学、口播、课程、产品示范）。把素材放进文件夹后，通过 Claude Code、Codex、MiniMax Code、Cursor 等 AI Agent 用自然语言下达「剪干净」「做出完成影片」等指令，自动剪 NG、照讲稿上字幕、加字卡动画与音效。流程设七种停点让用户确认，提供浏览器剪辑台手动微调，规则与模板均为纯文本可复用。转档与渲染在本机完成，影片不需上传；依赖 git、Node.js 22+、ffmpeg、whisper、auto-editor、HyperFrames。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 AI Agent 用自然语言执行剪 NG、上字幕、加动画音效等剪辑任务
- 七种停点确认机制＋浏览器剪辑台/构图台/补录台手动微调
- 支持输出 MP4（1080p/4K、横式或直式）或拆解为剪映（CapCut）素材
- 风格、字卡、模板等五层均为纯文本文件，可跨项目复用个人风格

## 适用场景

- 常拍教学、口播、线上课程，剪 NG 和上字幕花很多时间
- 讲解影片需大量搭配萤幕录影和字卡
- 想把成品带去剪映（CapCut）继续剪辑
- 用直式规格产出 Shorts、Reels、抖音短片

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L27: **auto-edit-workspace 是免費開源的 AI 自動剪輯工具，專剪「一個人講解」的影片：教學、口播、線上課程、產品示範。** 它是一個資料夾，用 AI Agent 打開就能用。準備好影片、聲音、圖片這些素材，**用
> L41: > **English** — An open-source AI video editing workspace for talking-head videos. Drop in your footage, voice-over
> L84: 3. **說「幫我檢測環境」**：AI 照 setup/ 的手冊檢查 git、Node.js、ffmpeg、whisper、auto-editor、HyperFrames 和 10 支 Skill，先列清單問你，同意後一步一步裝好

## 星数曲线

```mermaid
xychart-beta
    title "dean9703111/auto-edit-workspace 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 74 --> 122
    line [78, 87, 91, 92, 96, 100, 101, 103, 104, 105, 108, 109, 110, 113, 114, 118, 118]
```

2026-12-02 78 → 2027-01-01 118（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3e6740f3fbc2` · [字段定义](../../DATASET.md)*
