# multivon-ai/multivon-eval

⭐ 26 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/multivon-ai/multivon-eval) · [官网](https://multivon.ai) · 组织维护

**Python 库：为 LLM 应用/RAG/agent 评测提供带置信区间的评分**

multivon-eval 是一个 Python 评测库，用于测试 LLM 应用、RAG 系统与 agent：定义任务用例、用确定性检查或 LLM judge 打分、比较基线与改进版本，输出含 95% Wilson 区间的通过率与 McNemar p 值。区分质量失败、judge 错误与跳过的检查，报告保存为本地 JSON/HTML/CSV/JUnit，支持 CI 门槛退出码。数据本地运行无需托管账号；LLM judge 需配置对应 provider SDK。当前版本 0.20.0，Python 3.10+，Apache 2.0。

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

- 每个运行打印带 95% Wilson 置信区间的通过率，版本比较用 McNemar p 值
- 44 个评估器分 7 层：确定性检查、LLM judge、agent 轨迹、对话、合规、多模态、一致性
- 区分质量失败、模型/judge 错误与跳过检查，CI 门槛对不确定证据返回独立退出码
- 本地保存 JSON/HTML/CSV/JUnit 报告，支持 open-weights 与本地 judge 路线

## 适用场景

- 为 RAG 或 agent 应用建立回归评测套件并接入 CI
- 比较基线与改动版本，检验提升是否在统计上可区分
- 用本地模型 judge 打分以避免托管 API 调用
- 审计 LLM judge 与人类标注的一致性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: multivon-eval is a Python library for testing LLM applications, RAG systems,
> L105: |Catch regressions|Deterministic checks, LLM graders, and saved baseline/proposal comparisons.|
> L141: Judge providers include Anthropic, OpenAI, Google, Ollama, and LiteLLM;

## 星数曲线

```mermaid
xychart-beta
    title "multivon-ai/multivon-eval 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-30 26 → 2026-12-29 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `cfb49dc96574` · [字段定义](../../DATASET.md)*
