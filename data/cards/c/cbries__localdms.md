# cbries/localdms

⭐ 6 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/cbries/localdms) · [官网](https://localdms.dev) · 个人维护

**自托管家庭文档管理系统：本地 LLM 辅助分类、OCR 与语义检索**

面向家庭和小型档案的自托管文档管理系统：以只读方式导入现有文档文件夹（含 NAS 挂载），提取文本并执行 OCR（德/英），用本地 Ollama 模型生成标题、类别、往来方、日期、金额、税务相关性等元数据建议并附文本证据，提供全文（德语词干化）、容错与语义搜索，另有可引用来源的自然语言文档问答和税务报告导出。部署基于 .NET、PostgreSQL 与 Docker Compose；无 Ollama 时导入、OCR 与常规搜索仍可用。作者自述为早期实验阶段，AI 输出需人工复核，文档主要面向家庭可信网络而非公网暴露。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Ollama 生成元数据建议并附文档文本证据，人工修正优先
- 全文/容错/语义三路搜索，可导航到 PDF 具体位置
- OCRmyPDF/Tesseract 处理扫描件（德/英），SHA-256 去重与移动/重命名检测
- 自述约 99% 实现由 GitHub Copilot 与 AI 编码代理（Fusion）生成

## 适用场景

- 把家庭扫描件与 PDF 归档成可语义搜索的文档库
- 在不联网的本地环境用本地模型自动整理文档元数据
- 用自然语言提问并附带来源引用地查询自己的文档
- 生成年度税务相关性报告并导出 CSV/Excel

## 场景标签

`文档问答` `语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L12: HomeDMS is a self-hosted, AI-assisted document management system for households and small archives. It imports
> L41: - **Usable without AI:** import, OCR, and conventional search work without Ollama; AI jobs can run when a model bec

## 星数曲线

```mermaid
xychart-beta
    title "cbries/localdms 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-14 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ebf4f00dd0db` · [字段定义](../../DATASET.md)*
