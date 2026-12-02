# AI-Application-and-Integration-Lab/MegaRAG

⭐ 77 · Python · NOASSERTION · 推送 2026-11-08 · [GitHub](https://github.com/AI-Application-and-Integration-Lab/MegaRAG) · 组织维护

**面向文档问答的多模态图谱 RAG 检索工具**

以 Python 包与 CLI 形式提供的多模态图检索问答工具：PDF 经 MinerU 解析后自动完成图谱构建与索引，查询时结合知识图谱与页面图像检索，对文本、图表和表格内容作答。默认配置使用本地 GME 嵌入模型和具备视觉能力的 OpenAI API 模型，可换用其他 LLM 提供方；更换模型需重建工作区索引。依赖 Python 3.10–3.12，采用自定义许可证，学术或商业使用需联系作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 自动走 MinerU → 图谱构建 → 索引流水线
- 知识图谱与页面图像检索结合，覆盖文本/图表/表格
- megarag init/ingest/query 三命令工作流，支持批量问题文件与 JSONL 输出
- 可配置 LLM API 端点与嵌入设备

## 适用场景

- 对论文、财报、手册等 PDF 提问并获取跨图文答案
- 批量提交问题文件生成 JSONL 答案文件
- 处理扫描件、表格与图片为主的演示文稿

## 场景标签

`文档问答` `知识图谱` `RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L8: Multimodal graph-based retrieval for document question answering. MegaRAG combines a knowledge graph with page-image
> L47: Every PDF goes through **MinerU → graph construction → indexing** automatically. The first ingestion downloads pars
> L80:   model: gpt-4o-mini

## 星数曲线

```mermaid
xychart-beta
    title "AI-Application-and-Integration-Lab/MegaRAG 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-02"]
    y-axis "stars" 73 --> 78
    line [74, 75, 76, 74, 76, 77, 77]
```

2026-10-30 74 → 2026-12-02 77（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e8e58f46df2d` · [字段定义](../../DATASET.md)*
