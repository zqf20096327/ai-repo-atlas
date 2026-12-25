# JehanneDussert/govllm

⭐ 33 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/JehanneDussert/govllm) · [官网](https://arxiv.org/abs/2605.24737) · 个人维护

**检测 LLM 评审模型与人类标注一致度的评测库与平台**

GovLLM 包含两部分：一个 Python 库，用 49 条带人工标注的语料测试 LLM judge，输出各 judge 与人类标注的一致率排名及'身份证'（哪些场景可用、哪些不可用）；一个自托管平台，持续对 LLM 回答打分并按治理标准路由用例，标准档位对齐 AI Act、GDPR、ANSSI、OWASP 与 RGAA，默认数据留在本地基础设施，且模型不评自身回答。库需 Python 3.11+ 与 Ollama；平台用 Docker compose、uv 与 Langfuse 运行。README 声明语料规模小、指标不构成合规证明等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 8 个本地小模型 judge 输出与人类标注的一致率排行榜
- 输出 judge'身份证'：标明可依赖与不可依赖的场景
- 平台按 AI Act/GDPR/ANSSI/OWASP/RGAA 标准档位持续打分
- 强制'不自评'：模型不评估自身回答

## 适用场景

- 在生产中采用某个 LLM judge 前，先验证它对人类标注的一致度
- 自托管一个持续给 LLM 回答打分的合规监控平台
- 按治理标准把不同用例路由到满足条件的模型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: ## Test your own judge
> L40: GovLLM is also a self-hosted platform. It scores your LLMs' answers continuously and routes each use case to the mo

## 星数曲线

```mermaid
xychart-beta
    title "JehanneDussert/govllm 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-09", "2026-12-18", "2026-12-25"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-26 30 → 2026-12-25 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `982bec3aaf93` · [字段定义](../../DATASET.md)*
