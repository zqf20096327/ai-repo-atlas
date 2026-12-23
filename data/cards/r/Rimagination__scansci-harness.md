# Rimagination/scansci-harness

⭐ 37 · Python · 推送 2026-12-21 · [GitHub](https://github.com/Rimagination/scansci-harness) · 个人维护 · 中文 README

**科研人员的文献综述桌面工作台：检索、证据问答与引用核验**

面向文献综述场景的 Windows 桌面应用：多源检索论文并导入 22 种格式的全文，在本地知识库做句子级证据召回（sqlite-vec 向量 + 词法双路融合），每条回答绑定原文高亮与引用，综述逐句核验出处，证据不足时明确说明。通过 Pi Agent 编排模型、工具与技能，另提供幻灯片/文档生成、多 OCR 解析回退、本地语音转写与视觉模型。密钥存系统凭据管理器，Agent 工具默认白名单限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 句子级证据检索，答案绑定原文、引用与定位
- sqlite-vec 向量与词法双路召回，本机可运行 BGE-M3/GTE 嵌入
- MinerU→Docling→MarkItDown→pypdf 多级解析回退，多 OCR 引擎切换
- 本地语音转写（Qwen3-ASR）与本地视觉模型（MiniCPM-V 4.6），音频/图片不上传

## 适用场景

- 为文献综述逐句核对引用出处
- 对比多篇论文对同一概念的定义并溯源原文
- 将 Zotero/Notion 知识库同步到本地做证据问答
- 从 PDF/DOCX 生成学术幻灯片

## 场景标签

`科研工具` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9:  证据优先的科研 AI 工作台：从找论文到交付成果，每一步都能回到原文。
> L10:  多源检索并获取全文，在本地知识库做句子级证据召回、原文高亮与引用核验，支撑证据问答和文献综述。
> L20: **A desktop research assistant for literature reviews.** Search for papers, retrieve available full text and check 

## 星数曲线

```mermaid
xychart-beta
    title "Rimagination/scansci-harness 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37]
```

2026-12-21 35 → 2026-12-23 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9b1b815da71c` · [字段定义](../../DATASET.md)*
