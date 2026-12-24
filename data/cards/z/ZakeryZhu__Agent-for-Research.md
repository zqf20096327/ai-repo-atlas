# ZakeryZhu/Agent-for-Research

⭐ 98 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ZakeryZhu/Agent-for-Research) · 个人维护 · 中文 README

**Zotero 科研助手插件：读 PDF、OCR、索引与带引用的问答**

面向 Windows 与 Apple Silicon 的 Zotero 插件，为研究者提供论文阅读、多论文对比、文献库检索、扫描页 OCR 与在线文献检索。本地运行时负责文本抽取、关键词索引、RapidOCR 与嵌入/重排，客户端通过 MCP 以只读工具访问文献库。安装 .xpi 后需约 2 GB 本地空间；支持直连 Codex/Claude Code/Antigravity/DeepSeek Harness 等客户端或填入模型 API key。macOS 原生组件未经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 论文问答引用回跳 PDF 原页，可核验出处
- 本地 RapidOCR 或云 MinerU 使扫描页可检索可引用
- 支持 Chrome/Edge 扩展检索已登录数据库或 TinyFish 公共搜索
- 可导入 SKILL.md 技能并在聊天中以 / 选用

## 适用场景

- 在 Zotero 中向论文提问并核验引用原文
- 跨文献库对比多篇论文的方法与局限
- 检索自己的文献库中相似段落并定位页码
- 让扫描版 PDF 可全文检索

## 场景标签

`科研工具` `OCR` `文档问答` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L1: Agent for Research
> L3:  Search and compare papers in Zotero. Follow citations back to the source.
> L163:  Zotero PDFs feed a local index with optional OCR. The research agent combines relevant passages with optional web

## 星数曲线

```mermaid
xychart-beta
    title "ZakeryZhu/Agent-for-Research 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 74 --> 85
    line [75, 84]
```

2026-12-23 75 → 2026-12-24 84（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f32f282cdba7` · [字段定义](../../DATASET.md)*
