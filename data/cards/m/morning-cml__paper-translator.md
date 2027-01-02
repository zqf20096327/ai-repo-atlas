# morning-cml/paper-translator

⭐ 25 · Python · 推送 2026-12-30 · [GitHub](https://github.com/morning-cml/paper-translator) · 个人维护 · 中文 README

**给中国科研工作者的论文翻译与双栏精修桌面工作台**

本机桌面应用，围绕统一的 Canonical Document IR 提供三条处理轨道：arXiv/LaTeX 源码级重编译（AST 保护公式/宏、TeX Live 沙箱编译、SyncTeX 双向定位）、无源码 PDF 深度排印（多栏分析、三线表重构、HarfBuzz 多语种字体回退、RapidOCR 扫描识别、可选 VLM 增强）、以及 DOCX/PPTX/EPUB/Markdown/HTML/SRT 统一接入。内置四阶段异步翻译流程、SQLite 翻译记忆库与方向感知术语库，提供双栏同步校对工作台，可逐段锁定精修或换模型重译并局部回写 PDF。仅支持 Windows 10/11 x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条轨道共享同一文档中间表示：LaTeX 源码编译、PDF 深度排印、多格式统一接入
- 四阶段翻译流程（画像→术语抽取→滑窗翻译→质检/Critic）+ SQLite WAL/FTS5 翻译记忆库
- 双栏同步工作台支持逐段精修锁定、换模型重译、单页局部回写 PDF
- 内置 183 条 CS 术语表，支持历史术语 CSV 一键导入

## 适用场景

- 把 arXiv 论文翻译成保留排版的中文或双语 PDF
- 无源码的扫描/复杂版面 PDF 的深度翻译与排印
- 逐段精修机器译文并锁定，避免整篇重跑
- 批量处理 DOCX/PPTX/EPUB/SRT 等科研办公文档的双语转换

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: 面向中国科研工作者的**本机桌面高精度论文翻译与双栏交互精修工作台**。
> L5: 围绕统一的 **Canonical Document IR（规范文档中间表示）**，同时打通 **arXiv / LaTeX 源码级重编译**、**无源码 PDF 深度理解与 HarfBuzz 富文本排印**、以及 **DOCX /
> L108: - **主翻译模型**：`PAPER_TRANSLATOR_PROVIDER`、`PAPER_TRANSLATOR_API_KEY`（或各厂商专用变量 `DEEPSEEK_API_KEY`、`OPENAI_API_KEY`、`M

## 星数曲线

```mermaid
xychart-beta
    title "morning-cml/paper-translator 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 26
    line [20, 21, 22, 23, 24, 25, 25]
```

2026-12-04 20 → 2027-01-02 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fcc2f6bd4157` · [字段定义](../../DATASET.md)*
