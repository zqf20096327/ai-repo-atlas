# lilyzono-world/lilyzono

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/lilyzono-world/lilyzono) · 个人维护

**翻译漫画/韩漫/国漫的 Windows 应用：语音或文字下指令即可**

开源 Windows 桌面应用，包含三个部分：LilyDive 通过语音或文字指令驱动应用执行翻译流程；Studio 提供漫画翻译完整管线（打开图像/CBZ/PDF/PSD、检测与 OCR、抹除文字并重绘背景、翻译、排版、导出 PNG/PSD/PDF/CBZ）；Companion 在原窗口上叠加显示翻译。文本检测、抹除与语音识别在本地运行，下载模型后可离线使用，无需 NVIDIA 显卡。翻译可选在线服务（Google、ChatGPT、各类 API key 服务）或本地模型（多为日文→越南语方向）。应用未代码签名，需 64 位 Windows 10/11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音/文字指令驱动应用操作，简单指令本地解析无需 AI 模型
- 本地运行检测、OCR、抹字与排版，下载模型后可离线，无需 NVIDIA 显卡
- 支持 9 种本地翻译模型与多种在线翻译服务（Google/ChatGPT/API key 类）
- 危险操作需手动点击 Allow 确认，语音说 allow 不被接受

## 适用场景

- 把日文/韩文/中文漫画翻译成越南语、英语等 8 种语言
- 批量处理整章漫画的检测、抹字、翻译与排版
- 在浏览器或漫画阅读器中滚动时实时翻译当前画面
- 通过语音指令免手动操作翻译流程

## 场景标签

`OCR` `语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Say “translate page 2”, and LilyDive does it. A free, open-source Windows app that translates manga, manhwa and man
> L23: The app finds, removes and letters text on your computer and sends no picture anywhere for it. Once the models are 

## 星数曲线

```mermaid
xychart-beta
    title "lilyzono-world/lilyzono 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-24 30 → 2026-12-26 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d9eb033fa199` · [字段定义](../../DATASET.md)*
