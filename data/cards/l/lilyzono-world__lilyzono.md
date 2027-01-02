# lilyzono-world/lilyzono

⭐ 59 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lilyzono-world/lilyzono) · 个人维护

**给漫画读者的本地漫画翻译 Windows 应用：浏览器内实时看译文**

开源 Windows 应用（Apache 2.0），面向漫画/韩漫/国漫读者与译者。三个模块：Companion 在浏览器或阅读器窗口上叠加实时译文（滚动后约 0.4-0.7 秒）；Studio 执行完整流程——打开图片/CBZ/ZIP/PDF/PSD、检测气球并 OCR、抹字重绘、翻译、排版、导出 PNG/PSD/PDF/CBZ，并含批量处理与书架；LilyDive 提供英文/越南语语音控制，简单指令本地解析无需 AI 模型，复杂指令交给接入的模型并逐步确认。文本查找/抹除/排版均在本地运行，模型下载后可离线；提供 RTX 4060 笔记本与无显卡下的耗时实测数据。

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

- 本地检测、抹字、重绘与排版，模型下载后可离线，不发图片到外部
- Companion 在任意阅读窗口上实时叠加译文，滚动后亚秒级完成
- LilyDive 语音/文字操控，内置语音识别支持 78 种语言，无需显卡
- Translator 可选 Google Translate、ChatGPT 账号登录或多种 API key 接入

## 适用场景

- 读日文/韩文/中文原版漫画时实时看本国语言译文
- 整章扫描网页漫画后在 Studio 里批量翻译并导出
- 手动调整对话框排版、统一术语与查找替换译文

## 场景标签

`语音识别` `OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Open a comic in your browser, and the Companion letters it in your language in under a second. A free, open-source 
> L25: The app finds, removes and letters text on your computer and sends no picture anywhere for it. Once the models are 
> L107: 2. **Detect & OCR** finds balloons, text outside them and sound effects, and reads the original.

## 星数曲线

```mermaid
xychart-beta
    title "lilyzono-world/lilyzono 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 61
    line [30, 31, 32, 52, 55, 59, 59]
```

2026-12-24 30 → 2027-01-02 59（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d21f1fd6a0e3` · [字段定义](../../DATASET.md)*
