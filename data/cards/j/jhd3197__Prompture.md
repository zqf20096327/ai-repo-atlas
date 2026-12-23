# jhd3197/Prompture

⭐ 18 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jhd3197/Prompture) · [官网](https://jhd3197.github.io/Prompture/) · 个人维护

**从 LLM 提取结构化 JSON 的 Python 库：模式校验+多提供商**

API 优先的 Python 库，将 LLM 响应转为经模式校验的结构化数据：定义 JSON schema 或 Pydantic 模型，通过统一的 provider/model 字符串路由到 36+ 提供商，返回带 token 统计与成本计算的类型化输出，含自动 JSON 修复与多模型回退。核心包仅是编排层，提供商 SDK 按需以 extras 安装；本地提供商（Ollama/LM Studio）无需密钥即可使用。另提供 Agent 能力层（无密钥网页搜索/读取、转录、RAG 栈）与 OpenAI 兼容服务器模式。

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

- 统一 provider/model 字符串接入 36+ 提供商
- JSON schema 强制与 Pydantic 模型直接填充，含自动修复
- 多模态驱动：embeddings、rerank、图像、视频、TTS/STT
- prompture serve 提供 OpenAI 兼容服务器路由到任意提供商

## 适用场景

- 把自由文本 LLM 输出转成带校验的 Pydantic 数据
- 跨多个模型跑同一批结构化提取做对比测试
- 为 agent 添加无密钥网页搜索、转录与 RAG 能力

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Prompture** is a Python library that turns LLM responses into validated, structured data. Define a schema or Pyda
> L87: - 36+ providers under a unified `provider/model` string — see Providers
> L124: - `prompture serve` — OpenAI-compatible server (`/v1/chat/completions`, `/v1/embeddings`, `/v1/coding-agents`, …) 

## 星数曲线

```mermaid
xychart-beta
    title "jhd3197/Prompture 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-10", "2026-12-23"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-24 16 → 2026-12-23 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `6ddf60e60d6f` · [字段定义](../../DATASET.md)*
