# langchain-ai/lca-langchainV1-essentials

⭐ 80 · Jupyter Notebook · MIT · 推送 2026-11-24 · [GitHub](https://github.com/langchain-ai/lca-langchainV1-essentials) · 组织维护

**LangChain V1 课程示例仓库：配置模型访问并运行教程练习**

langchain-ai 组织下的 LangChain V1 基础课程配套仓库，包含 python、python_local、js 三个语言目录的练习示例。核心内容为模型访问配置：默认直连 provider（.env 中配置 OPENAI_API_KEY 或 ANTHROPIC_API_KEY），可选启用 LangSmith Gateway 由工作区托管 provider 密钥；python_local 目录供学生使用本地存储的 LLM。依赖 langchain-openai、langchain-anthropic、langchain-core 等库，通过各语言子目录的 README 同步安装，并提供环境变量检查脚本 doublecheck_env 与 check-env.mjs。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持直连 provider 与 LangSmith Gateway 两种模型访问方式
- python_local 目录支持使用本地存储的 LLM（Ollama）
- 提供 Python/JavaScript 环境变量检查脚本

## 适用场景

- 学习 LangChain V1 的基础用法与模型接入配置
- 在无云 provider 密钥的环境下用本地 Ollama 模型完成课程练习
- 为 LangSmith 工作区配置网关模型访问

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # lca-langchainV1-essentials
> L3: **NOTE:** We have added the ./python_local directory for students who would prefer using locally stored LLMs.
> L5: See the ./python, ./python_local or ./js directorys for their respective READMEs

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/lca-langchainV1-essentials 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-23", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 75 --> 81
    line [76, 77, 78, 79, 80, 80]
```

2026-12-03 76 → 2027-01-02 80（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9625389bca12` · [字段定义](../../DATASET.md)*
