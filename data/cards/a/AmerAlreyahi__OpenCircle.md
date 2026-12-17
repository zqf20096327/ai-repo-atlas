# AmerAlreyahi/OpenCircle

⭐ 82 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/AmerAlreyahi/OpenCircle) · [官网](https://ameralreyahi.com/projects/opencircle) · 个人维护

**Windows/Linux 屏幕圈选搜索、离线翻译与截图标注工具**

Rust 编写的 Windows/Linux 原生程序，把圈选搜索、屏幕文字读取（OCR）、整屏就地翻译、AI 问答和截图标注/录屏集中到几组快捷键。翻译默认在本地离线运行（含一次性模型下载），搜索与 AI Mode 在用户自己的浏览器中打开，本地聊天可接入多家模型服务或本地运行时；MIT 许可，无账号、无遥测，安装包与 AppImage/deb/rpm 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 圈选/框选屏幕任意内容后选择搜索、复制文本、翻译或问 AI
- 整屏就地翻译面向游戏界面，离线运行（51 个直译模型）
- 截图标注工具栏：形状、步骤卡、Hide/Redact、长截图拼接、录屏录音
- 本地 AI 聊天支持多家服务商密钥及本地 Ollama/LM Studio

## 适用场景

- 游戏画面中文字的整屏就地翻译与角色名词汇表管理
- 圈选屏幕内容直接发起 Google Lens 搜索或向 AI 提问
- 截取屏幕区域并标注、遮挡敏感文字后分享
- 从屏幕上直接选取和复制无法选中的文本

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L51: - **Translate in place, built for games.** Press `Alt+Shift+T` to translate the
> L116: - **Ask AI about your selection.** No key needed: the question and the circled picture
> L119:  Mistral, DeepSeek, xAI, a local Ollama or LM Studio, or your own server, each

## 星数曲线

```mermaid
xychart-beta
    title "AmerAlreyahi/OpenCircle 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17"]
    y-axis "stars" 55 --> 84
    line [57, 60, 62, 64, 65, 66, 68, 69, 77, 79, 80, 82, 82]
```

2026-11-18 57 → 2026-12-17 82（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `16c3596da2ce` · [字段定义](../../DATASET.md)*
