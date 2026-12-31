# KrintCoding/Translato

⭐ 26 · C# · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/KrintCoding/Translato) · [官网](https://github.com/KrintCoding/Translato/releases/latest) · 个人维护

**Windows 屏幕文本翻译覆盖工具：识别并原地覆盖显示译文**

Windows 桌面工具，用 F8 框选屏幕任意区域（游戏、漫画、视频、应用），本机 PaddleOCR 模型识别文字，调用所选翻译服务后把译文绘制在原位置的透明窗口中；Shift+F8 可钉住字幕行持续替换。识别离线运行，截图不留存不上传。默认翻译服务 MyMemory 免注册可用，可接入 DeepL、Google、OpenAI、Ollama 等，并支持云端失败时回退。提供安装包、便携版与源码构建（.NET 10）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机 PaddleOCR 识别 25 种语言，无需联网与语言包
- 译文按原文布局绘制（栏、菜单、表格），样式可自定义
- 支持 MyMemory/DeepL/Google/OpenAI/Ollama 等多种翻译服务
- 安装版自动更新并校验 SHA-256，无遥测

## 适用场景

- 玩游戏时把日文对话和字幕实时翻成中文
- 看漫画或文档时框选文字原地查看译文
- 看视频/直播时钉住字幕行持续显示翻译
- 用本地 Ollama 翻译避免文本离开本机

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L25:  Press F8 and drag a frame around the text. The translation appears in its place.
> L31: Built-in PaddleOCR models read the text without an internet connection and without language packs. Only the recogni
> L34: MyMemory works for free with no sign-up. Add a key for DeepL, Microsoft, Google, OpenAI, Claude, Gemini or OpenRout

## 星数曲线

```mermaid
xychart-beta
    title "KrintCoding/Translato 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1 --> 28
    line [3, 7, 15, 17, 21, 23, 24, 25, 26, 26]
```

2026-12-02 3 → 2026-12-31 26（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8961a9fb2600` · [字段定义](../../DATASET.md)*
