# jhd3197/Prompture

⭐ 18 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jhd3197/Prompture) · [官网](https://jhd3197.github.io/Prompture/) · 个人维护

**给开发者的 LLM 结构化 JSON 提取与多 provider 统一接入库**

Python 库：定义 JSON schema 或 Pydantic 模型，向任意 provider 发起调用并返回经过校验的类型化输出，内置 token 统计、成本计算与 JSON 自动修复。统一 provider/model 字符串路由 36+ provider，含 OpenAI 兼容 serve 模式、RAG 全栈、带工具与子代理的 DeepAgent、多模态驱动、韧性重试路由与响应缓存。核心包为编排层，provider SDK 与 RAG/向量库等均为可选 extra。另提供桌面托盘应用 Prompture Desk 跟踪用量与开销，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- schema 强制校验 + Pydantic 模型直接填充，含自动 JSON 修复
- 36+ provider 统一 provider/model 字符串路由，支持函数调用与流式
- 完整 RAG 栈：loader、chunker、BM25+向量混合检索、多向量库后端
- prompture serve 提供 OpenAI 兼容 API，prompture doctor 诊断本机环境

## 适用场景

- 在应用中把 LLM 输出变成经过校验的结构化数据
- 用一套接口在多家 LLM provider 之间切换与做跨模型对比测试
- 快速搭建带检索增强的问答或研究型 agent
- 本地运行 Ollama 无需 API key 做离线提取

## 场景标签

`RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Prompture** is a Python library that turns LLM responses into validated, structured data. Define a schema or Pyda
> L88: - 36+ providers under a unified `provider/model` string — see Providers
> L125: - `prompture serve` — OpenAI-compatible server (`/v1/chat/completions`, `/v1/embeddings`, `/v1/coding-agents`, …) 

## 星数曲线

```mermaid
xychart-beta
    title "jhd3197/Prompture 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-10", "2026-12-25"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-26 16 → 2026-12-25 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `9edde4b12a44` · [字段定义](../../DATASET.md)*
