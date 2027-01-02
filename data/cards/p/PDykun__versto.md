# PDykun/versto

⭐ 8 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/PDykun/versto) · [官网](https://versto.pashka.eu) · 个人维护

**面向 E-Ink 用户的电子书排版、管理与转换桌面套件**

跨平台电子书/漫画/有声书桌面套件，前身为 FBC GUI：直接指向用户现有文件夹管理 EPUB、CBZ/CBR、PDF、AZW3 等格式，不复制库文件到私有数据库；提供多格式转换、可视化 CSS 排版、漫画固定版式转换、本地 TTS 生成 .m4b 有声书，并原生连接 Kobo、Kindle、reMarkable、KOReader 设备做进度与标注双向同步。AI 功能（X-Ray、封面背景、TTS 引擎）为可选模块。macOS/Windows 提供安装包，Linux 提供 Qt-free 的 headless CLI。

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

- 多格式转换（EPUB/PDF/AZW3/DOCX/FB2 等 → 10 种输出格式）
- 原生 Kobo DB、Kindle MTP、reMarkable SSH/云与 KOReader KOSync 同步
- 本地 TTS → .m4b 有声书，支持 10 个引擎（含 Ollama TTS）
- 漫画工作室：CBZ/CBR/PDF 转固定版式 EPUB/KEPUB，含 Webtoon 切分

## 适用场景

- 为 Kindle/Kobo 等电纸书设备转换与传输电子书
- 把漫画/网文转成适合 E-Ink 阅读的固定版式
- 用本地 TTS 把电子书生成离线有声书
- 管理本地电子书库并同步阅读进度与标注

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L4: *Lightweight Calibre alternative without library duplication — cross-platform E-Book, Comic/Manga, E-Reader & Offlin
> L6: *Native **Kobo DB**, **Kindle MTP/USB**, **reMarkable (USB/SSH/Cloud)** & **KOReader (KOSync + OPDS 1.2)** hub with 
> L37: **Versto** *(formerly **FBC GUI**)* started as a visual studio for `fb2cng` and has grown into a fast, native deskt

## 星数曲线

```mermaid
xychart-beta
    title "PDykun/versto 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 9
    line [5, 6, 7, 8, 8]
```

2026-12-21 5 → 2027-01-02 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `5007bff53979` · [字段定义](../../DATASET.md)*
