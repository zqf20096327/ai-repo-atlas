# ksurik-glitch/local-rag-lab

⭐ 5 · Python · 推送 2026-12-29 · [GitHub](https://github.com/ksurik-glitch/local-rag-lab) · 个人维护 · 中文 README

**本地 CLI RAG 系统：经 LM Studio API 检索本地文档并回答**

基于 Python 的命令行 RAG 系统，通过 LM Studio 本地 API（127.0.0.1:1234/v1）完成嵌入与问答。机制包括：index.json 签名缓存（仅在文档变动时重建索引）、per-source 多样化检索配额（TOP_K=6、每文件配额 1，强制跨文件比较）、相似度低于阈值 0.08 时拒答以降低幻觉风险。README 以 v1/v2 对比说明缓存、检索多样性与拒答三项改进，验证情境含跨档比较、缓存命中与低分拒答；冷启动/缓存载入耗时数据待作者自行填入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- index.json 签名缓存：文档未变时跳过 Embedding API 调用直接载入
- per-source 检索配额（TOP_K=6、PER_SOURCE_QUOTA=1）避免单一文档占满结果
- 相似度阈值 0.08 的硬性拒答机制
- 完全本地运行，依赖 LM Studio API 端点

## 适用场景

- 在本地离线环境对个人文档做检索问答
- 多份报告类文档的跨文件检索比较
- 需要低相关问题时拒答而非编造的问答场景

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Local CLI RAG system using LM Studio API (`http://127.0.0.1:1234/v1`), per-source diverse retrieval, `index.json` si
> L13: |**拒答機制 (Refusal)**|無硬性門檻|`MIN_SCORE_THRESHOLD=0.08`|相似度低於門檻時直接拒答，降低幻覺風險|

## 星数曲线

```mermaid
xychart-beta
    title "ksurik-glitch/local-rag-lab 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `079612c19ce8` · [字段定义](../../DATASET.md)*
