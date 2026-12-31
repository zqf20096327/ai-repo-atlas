# win4r/GraphRAG4OpenWebUI

⭐ 605 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/win4r/GraphRAG4OpenWebUI) · [官网](https://www.bilibili.com/video/BV1gPkCYEENe/) · 个人维护 · 中文 README

**为 Open WebUI 接入 GraphRAG 检索能力的 API 服务**

提供 OpenAI 格式 API 的检索服务，将 Microsoft GraphRAG 技术集成到 Open WebUI：支持本地知识库搜索、全局搜索、Tavily 网络搜索及三者合并的综合搜索。可通过环境变量配置 Ollama、LM Studio 本地大模型与本地 embedding 模型，实现不依赖外部 API 的运行方式。以 Python 源码方式安装，需在 INPUT_DIR 准备 Parquet 文件，异步运行于 localhost:8012。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种检索模式：本地/全局/Tavily 网络搜索及综合搜索
- 支持 Ollama、LM Studio 本地 LLM 与本地 embedding 模型
- 提供 OpenAI 兼容端点 /v1/chat/completions 与 /v1/models，可直接接入 Open WebUI

## 适用场景

- 在 Open WebUI 中检索本地 GraphRAG 知识库
- 合并本地知识与网络搜索做综合问答
- 用本地模型搭建注重隐私的检索服务

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L13: GraphRAG4OpenWebUI is an API interface specifically designed for Open WebUI, aiming to integrate Microsoft Research
> L104: 3. Integration with Open WebUI:

## 星数曲线

```mermaid
xychart-beta
    title "win4r/GraphRAG4OpenWebUI 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-10", "2026-12-27", "2026-12-31"]
    y-axis "stars" 603 --> 607
    line [604, 605, 606, 605, 605]
```

2026-12-01 604 → 2026-12-31 605（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f36cb65cafc5` · [字段定义](../../DATASET.md)*
