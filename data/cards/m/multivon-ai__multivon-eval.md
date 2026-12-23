# multivon-ai/multivon-eval

⭐ 26 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/multivon-ai/multivon-eval) · [官网](https://multivon.ai) · 组织维护

**给 LLM 应用开发者提供带置信区间的本地评测库**

Python 库，用于测试 LLM 应用、RAG 系统与 agent：定义任务用例、用确定性检查或 LLM judge 评分、对比基线与候选版本，并以置信区间和配对比较区分质量退化、judge 出错与缺证据。运行与报告保存在本地（JSON/HTML/CSV/JUnit），无需托管账号；LLM judge 需配置 provider SDK 与 API key。提供 44 个评测器、CLI 初始化模板与 CI 门禁退出码，Python 3.10+，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 个评测器分 7 类，覆盖确定性检查、LLM judge、agent trace 与对话
- 分数与配对比较带置信区间，可将'无差异'作为可报告结果
- CI 门禁区分通过/失败/证据不确定三种退出码
- judge 支持 Anthropic、OpenAI、Google、Ollama、LiteLLM 及 OpenAI 兼容本地端点

## 适用场景

- 在 CI 中对 RAG 应用做回归检测并阻断质量下降
- 评估 agent 工具调用是否符合预期顺序与参数
- 用本地模型（Ollama）避免托管 judge 调用
- 对比基线与候选版本时报告置信区间而非仅看均值

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: multivon-eval is a Python library for testing LLM applications, RAG systems,
> L13: Runs and reports stay local; LLM graders call the judge provider you configure.

## 星数曲线

```mermaid
xychart-beta
    title "multivon-ai/multivon-eval 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-24 26 → 2026-12-23 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0ff13ebdbc53` · [字段定义](../../DATASET.md)*
