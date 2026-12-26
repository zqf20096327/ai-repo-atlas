# saravananbass12-tech/AstraMind_AI_Full_Project

⭐ 3 · Python · 推送 2026-12-24 · [GitHub](https://github.com/saravananbass12-tech/AstraMind_AI_Full_Project) · [官网](https://astramindaifullproject-4yxzs2ofddwsw4hgzqlape.streamlit.app/) · 个人维护

**给研究人员用的 Gemini 驱动文档问答与论文探索助手**

基于 Python、Streamlit、Google Gemini API 与 LangChain 构建的多功能研究助手 Web 应用：上传 PDF/DOCX/TXT/CSV 后提取文本、用 Gemini Embeddings 生成向量并存入本地 JSON，经 RAG 检索生成上下文回答；另支持图像分析、浏览器录音转录与文本转语音、通过 arXiv 与 Semantic Scholar 检索论文、用 NetworkX 绘制概念共现图，并保留本地会话历史。安装需自备 Gemini API key，本地 JSON 向量存储定位为演示级方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 文档问答：Gemini Embeddings + 本地 JSON 向量存储
- 图像分析与语音输入/文本转语音交互
- arXiv 与 Semantic Scholar 学术论文检索
- NetworkX 概念共现知识图谱可视化

## 适用场景

- 上传论文或报告后以对话方式检索文档内容
- 检索并浏览 arXiv/Semantic Scholar 学术论文
- 上传图片获取 AI 描述与相关回答
- 以图谱形式探索研究概念之间的关系

## 场景标签

`文档问答` `知识图谱` `RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L22: **AstraMind AI** is an AI-powered autonomous research assistant developed using Python, Google Gemini API, LangChai
> L48: |🔍 RAG-Based Q&A|Retrieves relevant document information for contextual answers.|

## 星数曲线

```mermaid
xychart-beta
    title "saravananbass12-tech/AstraMind_AI_Full_Project 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `602fddbcdf36` · [字段定义](../../DATASET.md)*
