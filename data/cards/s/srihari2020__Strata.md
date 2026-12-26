# srihari2020/Strata

⭐ 3 · Jupyter Notebook · 推送 2026-11-16 · [GitHub](https://github.com/srihari2020/Strata) · [官网](https://huggingface.co/Srihari2020/Strata-Qwen2.5-7B-Archaeology-LoRA) · 个人维护

**本地部署的考古领域 RAG 问答系统（Qwen2.5-7B LoRA）**

面向考古研究的本地部署 RAG 流水线，基于 Qwen2.5-7B-Instruct，用 Unsloth 与 QLoRA 在单张消费级 GPU（8GB VRAM）上完成微调。知识库由 Python 爬虫从 Crossref 等学术 API 抓取同行评审摘要与发掘报告，经 BAAI/bge-large-en-v1.5 嵌入存入 ChromaDB。Streamlit UI 内置正则意图路由，闲聊查询绕过向量库，深研究查询才触发 RAG；向量库无结果时模型被指示告知用户来源。支持导出 GGUF 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QLoRA 微调 7B 模型，单张 8GB VRAM 消费级 GPU 可训练
- Crossref 学术 API 自动抓取构建本地 ChromaDB 知识库
- Streamlit 意图路由：闲聊绕过 RAG，研究查询触发检索
- 支持导出 GGUF 格式，可跨 CPU/GPU 分载运行

## 适用场景

- 离线环境下查询考古发掘报告与结构历史
- 通过新增爬取脚本扩展知识库而无需重新训练模型
- 在消费级笔记本 GPU 上本地运行领域问答

## 场景标签

`RAG` `微调` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: Strata is a locally-deployed, 7-billion parameter Retrieval-Augmented Generation (RAG) pipeline built for deep archa
> L39: 1. **Smart Intent Routing:** Strata uses a custom regex router in its Streamlit UI. If you say "hello" or ask a gen

## 星数曲线

```mermaid
xychart-beta
    title "srihari2020/Strata 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7515eed28597` · [字段定义](../../DATASET.md)*
