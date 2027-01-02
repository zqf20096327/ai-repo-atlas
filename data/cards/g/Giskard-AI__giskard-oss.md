# Giskard-AI/giskard-oss

⭐ 6,041 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Giskard-AI/giskard-oss) · [官网](https://docs.giskard.ai) · 组织维护

**面向开发者的 LLM Agent 评测与红队测试库**

开源 Python 库，用于测试与评估 agentic 系统，v3 重写为模块化包集：giskard-checks 提供场景 API、内置断言与 LLM-as-judge 评估，giskard-scan 提供 Agent 漏洞扫描与 RAG/质量评估，覆盖提示注入、越狱、有害内容、刻板印象等 OWASP LLM Top-10 威胁类别，可从自然语言描述自动生成对抗测试集；底层由 giskard-core/llm/agents 三个基础库支撑。需 Python 3.12+，LLM judge 与扫描生成器需安装 provider extra 并配置 API key。v2 仍可用但不再积极维护，v2 的表格模型自动扫描与 Giskard Hub 不计划迁移到 v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- giskard-checks：场景 API + LLM-as-judge（Groundedness/Conformity/LLMJudge），针对非确定性输出
- giskard-scan：从自然语言描述自动生成红队对抗测试集，含内置提示注入 payload 数据集
- 模块化架构：checks/scan 两个稳定包 + core/llm/agents 三个基础库
- v2 Scan 与 RAGET 的后继者以 vulnerability_scan 与 quality_scan 内置于 giskard-scan

## 适用场景

- 上线前对多轮 Agent 做回归与安全红队测试
- 校验 RAG 回答是否基于检索到的上下文
- 按内容政策强制执行输出安全规则
- 对 ML 模型包装为 target 后做性能/偏差评估（v2 路径）

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L42: Giskard is an open-source Python library for **testing and evaluating agentic systems**. The v3 architecture is a m
> L46: |✅ Stable|`giskard-checks`|Testing & evaluation — scenario API, built-in checks, LLM-as-judge|
> L57: **Giskard Checks** is a lightweight library for creating evaluations (evals) that test LLM-based systems — from sim

## 星数曲线

```mermaid
xychart-beta
    title "Giskard-AI/giskard-oss 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5980 --> 6046
    line [5985, 5991, 5992, 5994, 5998, 6002, 6001, 6004, 6012, 6013, 6014, 6017, 6018, 6020, 6024, 6025, 6027, 6028, 6029, 6032, 6037, 6039, 6041, 6041]
```

2026-12-04 5,985 → 2027-01-02 6,041（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `8155bf371818` · [字段定义](../../DATASET.md)*
