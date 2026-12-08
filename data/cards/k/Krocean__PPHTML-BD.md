# Krocean/PPHTML-BD

⭐ 132 · PowerShell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Krocean/PPHTML-BD) · [官网](https://krocean.github.io/ppt-html-examples/) · 个人维护 · 中文 README

**让 AI 在 PowerPoint 幻灯片内嵌入可交互网页的 agent 技能**

一个面向 AI agent（Claude Code、Codex、Gemini CLI）的技能仓库：按用户口述内容生成 HTML 页面并打包为单个 .pptm 文件，在 PowerPoint 幻灯片放映中通过宏调用 WebView2（Edge 引擎）在幻灯片位置渲染网页；同时附带浏览器可打开的 .html 版本。提供 23 种示例页面、17 种主题、5 种演示结构模板，以及样式模仿、已有 PPT 转 HTML、HTML 转 PowerPoint 可编辑形状（.pptx）、放映中编辑/投票、自动放映检查等脚本。Windows 制作需 Windows 10/11 与 PowerPoint 桌面版，Mac 制作需 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 幻灯片放映中嵌入可滚动、动画、3D、输入框的实时网页（WebView2/IE11 回退/静态图三级降级）
- 支持 Claude Code、Codex、Gemini CLI 三种 agent 调用，也可不用 AI 直接运行 PowerShell/Python 脚本
- 一个 .pptm 文件跨 Windows/Mac 播放，宏被禁时可用 Microsoft 365 交互式内容或网页版
- 可将 HTML 重绘为无宏、可在 PowerPoint 中编辑形状的 .pptx

## 适用场景

- 把带交互演示（投票、画笔、输入）的内容做成可放映的 PPT
- 需要交付 .pptm/.pptx 文件但希望页面像网页一样动起来
- 把已有 PPTX 转为可在浏览器翻页、含演讲者备注的单文件 HTML

## 场景标签

 · 领域:办公/演示文稿工具

## 证据(README 行号)

> L19: AI(Claude Code·Codex·Gemini CLI)에게 "이 내용을 눌러 볼 수 있는 발표 자료로 만들어 줘"라고 말하면 `.pptm` 이 나옵니다.
> L126: |AI|쓰는 프로그램|
> L130: |Gemini|Gemini CLI (터미널의 `gemini`)|

## 星数曲线

```mermaid
xychart-beta
    title "Krocean/PPHTML-BD 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 84 --> 136
    line [88, 98, 104, 105, 118, 132, 132]
```

2026-12-02 88 → 2026-12-08 132（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `fce401ee8d83` · [字段定义](../../DATASET.md)*
