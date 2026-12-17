# PDykun/fbc-gui

⭐ 5 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/PDykun/fbc-gui) · [官网](https://pashka.eu/fbc_gui/) · 个人维护

**面向电子书用户的桌面 FB2/INPX 书库与格式转换工作台**

基于 Python/PyQt6 的桌面电子书工作台：支持 FB2/EPUB/MOBI/AZW3/DOCX/MD/TXT 等 9 种格式导入，通过 fb2cng 引擎输出 EPUB/KEPUB/AZW3/KFX/PDF 等 10 种格式；内置 INPX 本地书库（SQLite FTS5 全文检索、阅读追踪）、Wi-Fi/QR 与 OPDS 服务器、MTP/USB/Kobo/reMarkable/WebDAV 同步、可视化 CSS 与 E Ink 样式工作室、封面制作与本地 TTS 生成 .m4b 有声书。AI 功能（X-Ray 词汇表、封面背景）为可选开关。提供 macOS/Windows 安装包、Homebrew/WinGet 与 Linux headless CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种格式导入、10 种格式输出（含 KFX/AZW3/PDF），带 DRM 检测与元数据原子写回
- 本地 INPX 书库支持 70 万+ 图书与 SQLite FTS5 即时检索、阅读追踪与自定义书架
- 内置 Wi-Fi/QR Web Shelf 与 Mini-OPDS 1.2 服务器，无需 Docker
- 本地 TTS（9 引擎、声音克隆）导出 .m4b 有声书

## 适用场景

- 把 FB2 书库转换成 Kindle/Kobo 可读的格式并同步到设备
- 在本地管理几十万本 INPX 目录的图书并追踪阅读进度
- 通过 Wi-Fi/OPDS 向 KOReader、手机浏览器等无线分发图书
- 把电子书批量转成带章节的 .m4b 有声书

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: **Cross-platform e-book studio: multi-format converter (`FB2`, `EPUB`, `MOBI/AZW3`, `DOCX`, `MD`, `TXT`), Book Clean
> L31: **FBC GUI** is a fast, native desktop studio (**macOS Apple Silicon & Intel**, **Windows x64 & ARM64**) plus a **Qt
> L108: |**Spoiler-free AI X-Ray Glossary & Word Wise** (embed + native Kindle `XRAY.entities.*.asc`)|✅ LLM / offline + Ki

## 星数曲线

```mermaid
xychart-beta
    title "PDykun/fbc-gui 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 3 --> 6
    line [5, 4, 5, 5]
```

2026-12-12 5 → 2026-12-17 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `24285237d7f1` · [字段定义](../../DATASET.md)*
