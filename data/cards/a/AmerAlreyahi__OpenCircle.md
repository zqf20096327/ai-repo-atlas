# AmerAlreyahi/OpenCircle

⭐ 69 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/AmerAlreyahi/OpenCircle) · [官网](https://ameralreyahi.com/projects/opencircle) · 个人维护

**Windows/Linux 桌面圈选工具：圈屏搜索、屏幕翻译、截图标注**

Rust 编写的 Windows/Linux 原生程序，将圈选搜索（跳转 Google Lens/搜索）、屏幕文字读取（OCR）、整屏原位翻译（离线模型，面向游戏画面适配）、向 AI 提问、截图标注与录屏录音集成在若干快捷键后。翻译与文字读取可完全离线运行；搜索与 AI 默认在用户浏览器打开，也可配置 API key 在应用内对话。MIT 许可，无账号与遥测。安装方式为 Releases 下载或 Linux 一键脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整屏原位翻译，离线运行，针对游戏菜单/HUD 做排版适配，支持每游戏术语表
- 圈选后可选搜索/复制文字/翻译/问 AI，未选择前不发送任何内容
- 截图标注工具：形状、马赛克/隐藏、Pin、长截图拼接、步骤图，另含 Studio 编辑器与录屏录音
- 支持 OpenRouter/OpenAI/Anthropic/Gemini/Groq/Mistral/DeepSeek/xAI/Ollama/LM Studio 或自建服务

## 适用场景

- 游戏中整屏翻译外文菜单与任务文本
- 圈选屏幕任意内容直接跳转搜索引擎或向 AI 提问
- 截图并标注、打码后粘贴分享
- 离线读取并复制屏幕上无法选中的文字

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Circle to Search for Windows and Linux. Free and open source.
> L9: OpenCircle is one small native program for Windows and Linux that puts search,
> L109: - **Ask AI about your selection.** No key needed: the question and the circled picture

## 星数曲线

```mermaid
xychart-beta
    title "AmerAlreyahi/OpenCircle 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 75
    line [8, 9, 39, 48, 52, 53, 55, 56, 57, 60, 62, 64, 65, 66, 68, 69, 69]
```

2026-11-01 8 → 2026-12-06 69（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1f35163734b2` · [字段定义](../../DATASET.md)*
