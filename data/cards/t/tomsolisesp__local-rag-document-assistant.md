# tomsolisesp/local-rag-document-assistant

⭐ 4 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/tomsolisesp/local-rag-document-assistant) · 个人维护

**本地多 PDF 问答助手：引用原文出处的 RAG**

基于 FastAPI 的本地文档问答服务：上传文本型 PDF，经页面抽取与重叠分块建立内容寻址库，支持 BM25、多语言嵌入（E5）与混合检索三种模式，由本地 Qwen 生成回答。每条回答必须对应可验证的原文摘录并标注文档与页码，未通过词法相关性与模型支持校验的内容不展示，改写句不展示。仅支持文本 PDF（无 OCR，10 MB/300 页上限），推荐以单 worker 运行，检索相关性过滤偏保守且面向英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答与原文摘录一一对应，标注文档与页码
- BM25 / E5 嵌入 / 混合三种检索模式可选
- 启动脚本校验下载 Qwen 与 E5 模型权重
- 提供 100 题受控基准与召回率、延迟、弃答评估

## 适用场景

- 本地离线查阅多份 PDF 并追问细节
- 需要每条回答都能定位到原文页码的场景
- 自托管文档问答 API（/ask 接口）

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Ask questions across multiple text PDFs using local Qwen generation, keyword retrieval, multilingual embeddings or h
> L9: Install Python 3.11+ and llama.cpp (`brew install llama.cpp`), then run `./run.sh`. The launcher downloads checksum-
> L29: `document_assistant/core.py` handles retrieval and answer validation; `store.py` stores each document with its SHA-

## 星数曲线

```mermaid
xychart-beta
    title "tomsolisesp/local-rag-document-assistant 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `68e510ff7620` · [字段定义](../../DATASET.md)*
