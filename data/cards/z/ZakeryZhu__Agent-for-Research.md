# ZakeryZhu/Agent-for-Research

⭐ 169 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ZakeryZhu/Agent-for-Research) · 个人维护 · 中文 README

**面向研究者的 Zotero 集成 AI 科研助手插件：检索文献、问答与溯源**

以 Zotero 8–11 插件（.xpi）加本地运行时形式提供的 AI 科研助手：支持对单篇或多篇 PDF 提问、跨集合选文献对比、检索已同步的 Zotero 库（关键词索引 + 可选嵌入与重排）、通过浏览器扩展或 TinyFish 检索 Web of Science/CNKI 等数据库，并用本地 RapidOCR 或云 MinerU 处理扫描页。模型接入支持 Codex、Claude Code、DeepSeek Harness、Antigravity 直连或自有模型 API。Windows 需 .NET Framework 4.8 与 PowerShell，安装需约 2 GB 空间；macOS 原生组件未经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持单篇/多篇 PDF 问答，引用可回跳至 PDF 原页核验
- 通过 Chrome/Edge 扩展检索用户已登录的 Web of Science、CNKI 等数据库，或用 TinyFish 公网检索
- 本地 RapidOCR 与云 MinerU 两种扫描件 OCR 路径
- 可导入 SKILL.md 等技能文件，在聊天中以 / 调用

## 适用场景

- 读论文时对段落或图表提问并核对引文出处
- 跨集合选取多篇论文比较方法与结论
- 在已登录数据库的浏览器中检索并下载文献全文
- 让扫描版 PDF 可检索、可引用

## 场景标签

`科研工具` `文档问答` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3:  An open-source AI research assistant integrated into Zotero
> L43:  In API mode, use the Chrome or Edge extension to search databases you’re signed in to, including Web of Science an
> L166:  Zotero PDFs feed a local index with optional OCR. The research agent combines relevant passages with optional web

## 星数曲线

```mermaid
xychart-beta
    title "ZakeryZhu/Agent-for-Research 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 66 --> 178
    line [75, 84, 98, 110, 121, 125, 148, 161, 169]
```

2026-12-23 75 → 2027-01-01 169（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `971c82a46e53` · [字段定义](../../DATASET.md)*
