# JunyangLian/SourceLoom

⭐ 122 · Python · 推送 2026-12-17 · [GitHub](https://github.com/JunyangLian/SourceLoom) · [官网](https://yangzz.online/SourceLoom/)

**Windows 本地优先个人知识工作台：收集解析文档，答案可溯源核对**

拾源是一款 Windows 桌面端个人知识工作台：通过桌面小精灵或收件箱收集文件并解析为可检索正文，支持 PDF/Office/邮件等格式清单与内置离线 OCR（PP-OCRv6/RapidOCR）；检索基于内嵌 PostgreSQL 全文索引加 jieba 分词，可选接入 OpenAI 兼容或 Ollama Embedding 做语义融合；智能回答需外接生成模型并返回带编号引用。提供只读 MCP 服务供 Agent 检索。不内置生成模型，仅支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置随包分发的离线 OCR（PP-OCRv6 small/RapidOCR），无需额外配置
- 三路召回与证据选择，每条证据可打开原文件核对
- 内置只读 MCP 服务，供 Agent 检索资料、读取证据与查询表格
- 智能回答支持自动脱敏敏感信息并本地还原，local_only 项目拦截云端外发

## 适用场景

- 把散落硬盘的论文、报告、扫描件集中成可检索知识库
- 提问时核对答案所依据的原文片段与出处
- 让本地 Agent 通过 MCP 检索自己的文档资料
- 扫描件与图片的离线 OCR 识别

## 场景标签

`知识库管理` `文档解析` `RAG` `OCR` · 领域:知识与检索

## 星数曲线

```mermaid
xychart-beta
    title "JunyangLian/SourceLoom 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 11 --> 132
    line [21, 121, 122, 122]
```

2026-12-14 21 → 2026-12-17 122（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `dab0491c8323` · [字段定义](../../DATASET.md)*
