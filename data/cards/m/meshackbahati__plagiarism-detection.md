# meshackbahati/plagiarism-detection

⭐ 31 · Python · 推送 2026-11-27 · [GitHub](https://github.com/meshackbahati/plagiarism-detection) · [官网](https://cheataidetector.vercel.app) · 个人维护

**本地部署的抄袭与 AI 生成内容检测工具**

可本地部署的文档检测系统：抄袭检测提供词级指纹比对（无 ML 也能运行，标出具体抄写段落）与 Sentence-BERT 语义改写检测，跨批次用 pgvector 最近邻比较；AI 内容检测采用本地 HuggingFace 分类器加统计启发式（burstiness、词汇多样性、句子均匀度）混合判定。支持 PDF/DOCX/TXT/图片/压缩包上传，OCR 走 Tesseract，批量处理由 Celery 异步执行，输出 CSV/PDF 报告。Docker Compose 一键启动，提供 1GB 内存的轻量模式，数据不离开自建服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双信号抄袭检测：词级指纹 + Sentence-BERT 语义改写
- AI 检测混合本地分类器与统计启发式，可选外部 API
- 轻量模式在约 1GB 内存机器上运行（跳过约 580MB 本地模型）
- Tesseract OCR 处理扫描 PDF 与图片，ZIP/TAR 归档批量上传

## 适用场景

- 检查提交文档中的逐字抄袭与改写抄袭
- 判断文本是否为 AI 生成并获取评分报告
- 在无法使用外部服务的环境中离线检测文档

## 场景标签

 · 领域:文本分析/内容检测

## 证据(README 行号)

> L3: A locally deployable tool for detecting plagiarism and AI-generated content in documents and text. Designed to run o
> L7: - **Plagiarism Detection**: Two signals. Word-for-word fingerprinting finds copy-paste and shows the exact copied pa
> L8: - **AI Content Detection**: Hybrid approach combining a local HuggingFace classifier with statistical heuristics (bu

## 星数曲线

```mermaid
xychart-beta
    title "meshackbahati/plagiarism-detection 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-18", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31, 31]
```

2026-12-03 27 → 2027-01-01 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2bd519828712` · [字段定义](../../DATASET.md)*
