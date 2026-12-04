# langchain-ai/lca-langgraph-essentials

⭐ 73 · Jupyter Notebook · MIT · 推送 2026-11-24 · [GitHub](https://github.com/langchain-ai/lca-langgraph-essentials) · 组织维护

**LangGraph 精要课程仓库：配置模型访问密钥的环境教程**

该仓库是 LangGraph 课程（essentials）的模型访问配置说明：默认使用直连 provider 密钥（OPENAI_API_KEY / ANTHROPIC_API_KEY），可选择加入 LangSmith Gateway 模式，由工作区管理员配置 provider secrets 后通过工作区密钥调用模型。文档覆盖 .env 与 shell 两种配置方式、网关 URL 覆盖、环境变量优先级、Python/JavaScript 依赖版本要求，以及 Python 的 doublecheck_env 与 JavaScript 的 check-env.mjs 环境自检脚本。使用前需按各语言 README 同步依赖。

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

- 直连 provider 与 LangSmith Gateway 两种模型访问模式可切换
- Python doublecheck_env 与 JS check-env.mjs 环境变量自检，不外发凭据
- 覆盖 Python 与 JavaScript 双语言 lockfile 及版本要求
- Ollama 示例保持本地运行，网关标志不改变其托管行为

## 适用场景

- 跟随 LangGraph 课程时配置课程所需模型密钥
- 在受限工作区通过管理员配置的网关统一调用模型
- 切换 provider 前校验本地环境变量是否齐全

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: **Direct provider access is the default.** Copy `example.env` to `.env` in the
> L10: **LangSmith Gateway is opt-in.** Your workspace administrator must first
> L46: Sync dependencies using the language README. Python requires

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/lca-langgraph-essentials 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-14", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 68 --> 74
    line [69, 70, 71, 72, 73, 73]
```

2026-11-01 69 → 2026-12-04 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `790d61d39867` · [字段定义](../../DATASET.md)*
