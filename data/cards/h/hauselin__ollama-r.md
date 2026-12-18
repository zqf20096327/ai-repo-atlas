# hauselin/ollama-r

⭐ 131 · R · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/hauselin/ollama-r) · [官网](https://hauselin.github.io/ollama-r/) · 个人维护

**R 开发者本地运行 Ollama 语言模型的 R 库**

ollamar 是连接 R 与 Ollama 的 R 语言库，通过 Ollama REST API（httr2 发送 HTTP 请求）调用本地运行的语言模型。库内处理对话历史等 LLM 标准数据结构，输出格式可选 dataframe、文本向量或列表，便于与其他 R 库集成及并行化。使用前提是本机已安装 Ollama 应用并启动本地服务器；发布于 CRAN，亦有 GitHub 开发版。曾于 JOSS 发表论文并附引用条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Ollama REST API，经 httr2 库发送 HTTP 请求
- 支持 dataframe、文本/向量、列表等多种返回格式
- 统一处理对话/聊天历史等 LLM 标准数据结构
- 发布于 CRAN，并提供 GitHub 开发版安装途径

## 适用场景

- 在 R 工作流中调用本地运行的语言模型
- 将 LLM 输出以 dataframe 形式接入 R 数据分析管道
- 从 Python/JavaScript 迁移到 R 时沿用熟悉的 Ollama 接口风格

## 场景标签

 · 领域:LLM 基础设施/客户端库

## 证据(README 行号)

> L9: The Ollama R library is the
> L27: information. This library uses the [Ollama REST API (see documentation
> L84: `ollamar` uses the `httr2` library

## 星数曲线

```mermaid
xychart-beta
    title "hauselin/ollama-r 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 129 --> 132
    line [130, 131, 131]
```

2026-12-10 130 → 2026-12-18 131（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `88ab4d69b0a1` · [字段定义](../../DATASET.md)*
