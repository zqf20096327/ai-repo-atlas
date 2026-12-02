# izam-mohammed/ragrank

⭐ 47 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/izam-mohammed/ragrank) · [官网](https://ragrank.readthedocs.io/) · 个人维护

**RAG 流水线评测工具库：给问答质量打分并可接入 CI**

Python 库，读取问题、检索上下文与回答，输出 faithfulness、relevancy、context 系列等 LLM 评审指标及无需 LLM 调用的免费指标（hit_rate、token_f1、rouge_l 等），每个指标标注成本层级。支持自定义 LLM 后端（LiteLLM/LangChain/LlamaIndex 包装器或自实现 BaseLLM）、内置 FakeLLM 离线测试、指标阈值门禁、pytest 插件、CLI（YAML/JSON 配置）、成本统计与磁盘缓存、HTML 报告。面向构建 RAG 应用的开发者做回归测试与版本对比。项目声明仍在开发中，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- judged 与 free 两类指标，free 指标无需 LLM、结果确定
- faithfulness 拆分为 claim 并逐条对照上下文给出支持度
- align() 用人工标注衡量评审模型与人的偏差
- pytest 插件与阈值断言可接入测试/CI 门禁

## 适用场景

- 评测我的 RAG 应用的回答忠实度与相关性
- 在 CI 里用指标阈值拦截质量回归
- 不花 API 费用先用 FakeLLM 搭好评测流水线
- 对比新旧两版 RAG 流水线的指标差异是否为噪声

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: ragrank scores your RAG pipeline so you don't have to squint at outputs and go "yeah, that
> L13: numbers you can put in CI.
> L47: from ragrank import evaluate

## 星数曲线

```mermaid
xychart-beta
    title "izam-mohammed/ragrank 星数(近 2 点)"
    x-axis ["2026-10-30", "2026-12-02"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-10-30 47 → 2026-12-02 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2adcaba47ee3` · [字段定义](../../DATASET.md)*
