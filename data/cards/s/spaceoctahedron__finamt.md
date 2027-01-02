# spaceoctahedron/finamt

⭐ 134 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/spaceoctahedron/finamt) · 个人维护

**本地化处理收据发票并生成德国报税报表的 Python 库**

以 Python 包分发的 agentic 管道：将收据与发票扫描件经 OCR（PaddleOCR，Tesseract 回退）和四个专职 LLM agent（元数据、交易对手、金额、行项目）提取结构化数据，存入本地 SQLite，经 Web UI 审阅编辑后汇总为德国报税表（USt、UStVA、E-Bilanz、KSt 1 等），并可选通过官方 ERiC 库向 ELSTER 提交。全程离线运行，模型从 HuggingFace 首次下载后缓存。面向德国个体经营者与 GmbH 等需要整理报税凭证的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4-agent 提取管道：短提示词面向小型本地模型设计
- 本地优先：OCR、模型与数据库均在本机运行，模型从 HuggingFace 缓存后离线可用
- 类别映射德国 ELSTER 税表行项目（EÜR/UStVA）
- 可选通过官方 ERiC 库向 ELSTER 提交申报

## 适用场景

- 把成堆收据发票整理成报税就绪的账目
- GmbH 准备 USt/UStVA/E-Bilanz/KSt 报表数据
- 离线环境下从扫描 PDF 提取发票结构化信息

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: An agentic Python library for extracting structured data from receipts and invoices and preparing essential German 
> L26: finamt turns a pile of receipts and invoices into organized, tax-ready books, **fully offline**. You upload documen
> L31: - **4-agent pipeline**: specialised agents for metadata, counterparty, amounts and line items. Short, focused promp

## 星数曲线

```mermaid
xychart-beta
    title "spaceoctahedron/finamt 星数(近 19 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 141
    line [15, 38, 59, 72, 80, 85, 87, 89, 93, 98, 108, 111, 108, 107, 114, 120, 125, 130, 130]
```

2026-12-14 15 → 2027-01-02 130（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `7ce9eec3818d` · [字段定义](../../DATASET.md)*
