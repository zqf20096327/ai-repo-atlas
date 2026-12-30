# marceloasl99/local-doc-consolidator

⭐ 3 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/marceloasl99/local-doc-consolidator) · 个人维护

**把本地多格式文档合并成单一 Markdown 供 Microsoft 365 Copilot 引用回答**

本地运行的文档合并与 OCR 索引工具：读取文件夹中的 PDF、Word、Excel、PowerPoint、图片及多种文本格式，扫描页走本地 OCR，为每份文档分配 [001] 式 ID，生成带索引、图表目录与引用规则提示词的 corpus_completo.md，上传 Copilot 后可按文档出处引用。支持按 8 MB 上限分卷输出、近重复检测（至 20,000 文档）、审计报告记录失败与低置信 OCR。默认保留个人数据，可 --redact-pii 脱敏；全部处理在本地完成，无云 API 与遥测，仅安装 Python 依赖时联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 PDF/Word/Excel/PPTX/图片等格式，扫描页本地 OCR 并输出 Markdown
- 每份文档带 [001] 式 ID，配套 COPILOT_PROMPT.txt 引用规则
- 可选 corpus_rag.jsonl 导出与按文件夹/分卷输出
- 审计报告列出失败文件、无文本文档、低置信 OCR 与重复项

## 适用场景

- 把几百份混合格式公司文档整理成 Copilot 可回答的知识库
- 让 Copilot 回答时标注每个事实来自哪份文档
- 本地扫描件、收据、表单图片的 OCR 文本化

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L12: Copilot limits how many files you can attach and struggles to cite sources across scattered documents. This tool re
> L85: - Everything runs locally: no cloud APIs, no telemetry (a test enforces that no network library is imported).


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fabc3d87a349` · [字段定义](../../DATASET.md)*
