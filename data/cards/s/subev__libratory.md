# subev/libratory

⭐ 158 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/subev/libratory) · [官网](https://libratory.dev) · 个人维护

**在电脑或 iPhone 上把 PDF/EPUB 转成有声书并跟读**

桌面与服务器工具库：将 PDF、EPUB 及扫描页转成带章节标记的 M4B 有声书、带旁白高亮的跟读书或双语对照版。核心机制包括章节检测（规则优先、可选 AI、Tesseract/Surya/云视觉 OCR）、逐章编辑与重 narration、AI 翻译/改写变体（原文本保留）、BGE-M3 本地混合检索的书籍问答助手，以及 JSON API 与 MCP 服务器供 agent 驱动。默认离线运行，可自动探测 Ollama 与 LM Studio，或配置 API key 使用云服务；桌面许可为 PolyForm Noncommercial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF→M4B 有声书，自动章节检测与逐章控制
- 本地 BGE-M3 全文+语义检索，带可点击引用的书籍问答助手
- 支持 MCP 服务器与 JSON API，agent 可端到端生成有声书
- 双语跟读：句子配对、词级链接与交替播放

## 适用场景

- 把论文或书籍转成离线有声书在 iPhone 上听读
- 对扫描版或外文书做 OCR、翻译并双语对照朗读
- 用 AI 助手在个人书库中检索并回答问题
- 通过脚本或 MCP agent 批量把 PDF 转成音频

## 场景标签

`语音合成` `OCR` `文档问答` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L35: This repository contains the desktop and server tools. Clean up scanned text, translate or rewrite a chapter, and p
> L39: **Offline by default.** Once the models are downloaded, you can keep your books and audio on your own machine. Loca
> L54: - **JSON API and MCP** — plain endpoints so scripts can create books straight to audio, and an MCP server so an AI 

## 星数曲线

```mermaid
xychart-beta
    title "subev/libratory 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 148 --> 158
    line [149, 150, 151, 152, 153, 154, 155, 156, 157, 157]
```

2026-12-04 149 → 2027-01-02 157（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `284f58fde810` · [字段定义](../../DATASET.md)*
