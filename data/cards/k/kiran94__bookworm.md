# kiran94/bookworm

⭐ 32 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/kiran94/bookworm) · [官网](https://pypi.org/project/bookworm_genai/) · 个人维护

**用自然语言搜索本地浏览器书签的 LLM 工具**

bookworm 是一个 CLI 工具，读取本地浏览器的书签数据，通过 OpenAI embeddings 将其向量化存入本地向量数据库，支持自然语言查询（如搜索'Japan'可命中含'Osaka'的书签）。提供 sync（向量化书签）、ask（语义搜索）、export（导出 CSV）三个子命令。书签同步支持 Linux/macOS 上的 Chrome、Firefox、Brave，Windows 暂不支持；开发者可通过 integrations.py 添加新的浏览器集成。需配置 OPENAI_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenAI embeddings 的书签语义搜索，向量库存储在本地
- sync/ask/export 三个子命令：向量化、查询、导出
- 支持 Linux/macOS 的 Chrome、Firefox、Brave 书签读取
- 通过 integrations.py 可扩展新浏览器集成

## 适用场景

- 书签量大、记不清网址时用自然语言查找书签
- 跨多个浏览器的书签统一语义检索
- 将书签导出为 CSV 等格式

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: `bookworm` allows you to search from your local browser bookmarks using natural language. For times when you have a 
> L11: *In the example above, we search for the term “Japan.” While some results don’t explicitly mention the word, terms 

## 星数曲线

```mermaid
xychart-beta
    title "kiran94/bookworm 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-10 32 → 2026-12-09 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `d245ff489e2c` · [字段定义](../../DATASET.md)*
