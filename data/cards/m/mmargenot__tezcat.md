# mmargenot/tezcat

⭐ 23 · TypeScript · GPL-3.0 · 推送 2026-11-15 · [GitHub](https://github.com/mmargenot/tezcat) · 个人维护

**Obsidian 插件：随写作在面板中召回库内相关段落**

以 Obsidian 插件形式提供的「remembrance agent」：写作时根据光标附近文本，从笔记库其他位置检索相关段落，支持插入文本、插入链接、在上下文中打开等操作。默认使用 BM25 关键词检索，无需联网；可选语义与混合检索（RRF 融合），通过任何 OpenAI 兼容 embeddings API 的本地或云端服务实现。索引存储在设备本地 IndexedDB，可随时重建；无遥测。2.0 版要求 Obsidian 1.11.4 及以上，语义搜索需自行启用并配置嵌入服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 关键词检索为默认路径，零网络请求
- 可选语义/混合检索，支持 Ollama、LM Studio、llama.cpp 等本地或云端 OpenAI 兼容 embeddings 端点
- 自动过滤模板样板与库内常见措辞
- 索引存于本地 IndexedDB，可重建，无遥测

## 适用场景

- 写作时自动召回库内相关笔记片段并插入或链接
- 不离开编辑器的本地全文/语义搜索
- 隐私敏感场景下用本地嵌入服务做语义检索

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Tezcat is a remembrance agent for Obsidian. As you write, it shows passages from elsewhere in your vault that relate
> L7: Keyword search with a bm25 index is enabled by default and requires no network connection. Semantic and hybrid searc
> L26: - **Semantic search (optional).**: Semantic embedding vectors are computed from fragments of notes in your vault, u

## 星数曲线

```mermaid
xychart-beta
    title "mmargenot/tezcat 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-22"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-11-23 21 → 2026-12-22 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fb6b84c3b23a` · [字段定义](../../DATASET.md)*
