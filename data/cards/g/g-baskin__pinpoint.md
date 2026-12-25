# g-baskin/pinpoint

⭐ 3 · C# · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/g-baskin/pinpoint) · 个人维护

**macOS 截图标注与脱敏工具，内置 AI 代理代做标注**

用 Swift 编写的原生 macOS 截图与标注工具：支持区域/窗口/多屏捕获（可定时）、MP4 录屏（含系统音频与麦克风）、箭头/标注/马赛克/黑框脱敏等编辑、本地 OCR 文字提取、可搜索的捕获库与步骤指南生成。AI 部分为自然语言标注代理（如指定箭头位置、模糊人脸，可单步撤销）与录屏语音转写后生成 markdown 时间线供编码代理使用。自动脱敏在本地运行，无需 AI 与联网；密钥存于 macOS 钥匙串。另提供 Windows 预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言标注代理：文字指令直接编辑图像，单步撤销
- 本地自动脱敏：邮箱/API key/证件号/人脸等，无需 AI 与联网
- 录屏转写与关键帧导出，生成 markdown 时间线供编码代理使用
- 捕获库支持按名称、标签与图内文字检索，可生成步骤指南

## 适用场景

- 截图并给箭头、编号步骤后发给同事
- 让 AI 代理按英文指令完成标注与模糊处理
- 录屏讲解问题并转成 markdown 时间线交给编码代理
- 截图发送前自动脱敏邮箱、密钥与人脸

## 场景标签

`语音识别` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5: A native macOS screenshot and markup tool with a built-in AI agent. Capture, annotate, redact and hand off screensho
> L16: - **AI agent**: type "point an arrow at the Save button" or "blur the faces", and it edits the image. Each run undo

## 星数曲线

```mermaid
xychart-beta
    title "g-baskin/pinpoint 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a5069342a95e` · [字段定义](../../DATASET.md)*
