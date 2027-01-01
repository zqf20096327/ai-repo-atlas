# Krocean/PPHTML-BD

⭐ 225 · PowerShell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Krocean/PPHTML-BD) · [官网](https://krocean.github.io/ppt-html-examples/) · 个人维护

**让 AI 在 PowerPoint 幻灯片内嵌入可交互网页的 agent 技能**

以 SKILL.md 形式安装到 Claude Code、Codex、Gemini CLI 的技能：将文字内容写成 HTML 页面并打包为 .pptm，放映时通过宏在幻灯片窗口内以 WebView2 引擎运行网页，支持滚动、动画、Canvas、输入框；另提供 PPTX 转 HTML、HTML 转可编辑形状、放映中修改文字等脚本。Windows 制作需 PowerPoint 桌面版，Mac 制作需 Python 3.9+，可脱离 AI 直接用 PowerShell 脚本运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 幻灯片放映中通过 WebView2 引擎在原位运行 HTML 页面
- 支持 Claude Code / Codex / Gemini CLI 三种 agent 安装途径，也可纯 PowerShell 脚本使用
- 同时输出 Windows 版与 Mac 版 .pptm 及可独立打开的 .html 网页版
- 自动播放隐藏 PowerPoint 放映以逐页检查运行错误

## 适用场景

- 需要在 PPT 文件里展示可交互网页内容的演示
- 用自然语言让 AI 生成并修改演示文稿
- 把已有 HTML 页面（含 React/Vue 构建产物）嵌入现有 PPT
- 将 PPTX 转换为可在浏览器打开的单文件 HTML

## 场景标签

`代码生成` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L19: AI(Claude Code·Codex·Gemini CLI)에게 "이 내용을 눌러 볼 수 있는 발표 자료로 만들어 줘"라고 말하면 `.pptm` 이 나옵니다.
> L126: |AI|쓰는 프로그램|

## 星数曲线

```mermaid
xychart-beta
    title "Krocean/PPHTML-BD 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 86 --> 237
    line [98, 104, 105, 118, 132, 145, 159, 163, 167, 169, 182, 185, 184, 187, 189, 190, 193, 199, 206, 211, 212, 215, 219, 225, 225]
```

2026-12-03 98 → 2027-01-01 225（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1280b92a7a39` · [字段定义](../../DATASET.md)*
