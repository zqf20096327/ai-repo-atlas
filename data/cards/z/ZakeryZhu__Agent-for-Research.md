# ZakeryZhu/Agent-for-Research

⭐ 177 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ZakeryZhu/Agent-for-Research) · 个人维护 · 中文 README

**Zotero 内的 AI 科研助手插件：文献检索、问答与溯源**

集成到 Zotero 8–11 的 AI 研究助手插件：在个人文献库与在线数据库（Web of Science、CNKI 等）中检索论文，对 PDF 段落与图表提问并回跳到原文页面核对引用，支持多篇论文比较。本地索引文本、关键词与嵌入检索，扫描件通过本地 RapidOCR 或云端 MinerU 识别。模型接入支持 Codex、Claude Code、DeepSeek Harness、Antigravity、WorkBuddy 等本地客户端或自选模型 API；客户端通过 MCP 使用只读文献工具。需约 2 GB 安装空间，macOS 仅支持 Apple Silicon。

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

- Zotero 插件（.xpi），支持对 PDF 段落提问并回跳原文页核对引用
- 本地 RapidOCR / 云端 MinerU 处理扫描 PDF，支持嵌入检索与重排
- 可接入 Codex、Claude Code、DeepSeek Harness 等本地客户端或模型 API
- 浏览器扩展（Chrome/Edge）可检索已登录数据库，TinyFish 检索公共网页

## 适用场景

- 在 Zotero 中对论文段落和图表提问并核对引用出处
- 跨集合选择多篇论文，让 AI 比较方法与发现
- 在 Web of Science、CNKI 等数据库中检索文献并读取全文
- 让扫描版 PDF 可检索、可引用

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3:  An open-source AI research assistant integrated into Zotero
> L41: - **Find papers and check sources.** OpenAlex tools can search for papers and read available full text. Citation li
> L176:  Zotero PDFs feed a local index with optional OCR. The research agent combines relevant passages with optional web

## 星数曲线

```mermaid
xychart-beta
    title "ZakeryZhu/Agent-for-Research 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 66 --> 178
    line [75, 84, 98, 110, 121, 125, 148, 161, 169, 169]
```

2026-12-23 75 → 2027-01-02 169（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7d20b4baa765` · [字段定义](../../DATASET.md)*
