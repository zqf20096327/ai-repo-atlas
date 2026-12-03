# AhsanAyaz/ossclip

⭐ 63 · TypeScript · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/AhsanAyaz/ossclip) · [官网](https://ahsanayaz.github.io/ossclip/) · 个人维护

**面向口播视频创作者的本地 CLI 短视频成片工具**

本地优先的命令行视频制作工具：读取口播素材后剪切静音与口头填充词、生成按词对齐的动态字幕、按实测人脸构图取景，并可由 LLM 规划代码渲染的屏幕图形（标题卡、数据卡、图表、终端/聊天界面模拟）。转录通过本地 whisper.cpp 完成，渲染通过本地 Remotion 完成；网络调用仅限 LLM 规划（可用自己的 API key 或已有订阅）与可选的 publish 上传。默认输出 9:16 竖版，可用 --aspect 切换 16:9。提供交互式菜单、向导和浏览器直操作编辑器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 剪切静音/填充词并生成按词对齐的动态字幕
- 九种 Zod 校验的场景组件，LLM 规划前先验证 schema
- whisper.cpp 本地转录，支持多语言模型与 RTL 字幕排版
- ossclip edit 提供时间线、片段恢复、调色与音效放置的编辑器

## 适用场景

- 把一段口播录制快速成片为带字幕和图形的短视频
- 从长素材中自动选出最强的单个片段窗口产出
- 在浏览器编辑器里检查和修正自动剪辑的每个决定

## 场景标签

`语音识别` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L11: **A local-first CLI that turns a talking-head take into a finished short.** It cuts silence and filler words, write
> L32: Setup also offers to save an LLM key for `--produce` (the graphics planner): a logged-in Google Antigravity (`agy`)

## 星数曲线

```mermaid
xychart-beta
    title "AhsanAyaz/ossclip 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 55 --> 64
    line [57, 56, 57, 58, 59, 60, 61, 60, 63, 63]
```

2026-10-31 57 → 2026-12-03 63（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `842e4fd2ec0d` · [字段定义](../../DATASET.md)*
