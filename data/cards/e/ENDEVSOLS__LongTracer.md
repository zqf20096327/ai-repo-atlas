# ENDEVSOLS/LongTracer

⭐ 37 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/ENDEVSOLS/LongTracer) · [官网](https://endevsols.com/open-source/longtracer) · 组织维护

**给 RAG 应用核验 LLM 回答是否有据的幻觉检测库**

Python SDK，将 LLM 回答拆分为逐句声明，先用 all-MiniLM-L6-v2 双编码器做 STS 匹配源文档句子，再用 nli-deberta-v3-xsmall 交叉编码器做蕴含/矛盾/中性分类，输出信任分与幻觉标记。提供 check() 一行式 API、CLI 命令与类型化 CaseResult（含执行状态与策略门控）。内置 Web 仪表盘、阈值告警（Slack/Discord/Webhook/邮件）、OpenTelemetry 导出与多项目追踪，追踪数据可存 SQLite/Mongo/Postgres/Redis。核心不依赖向量库与 LLM，仅接收字符串输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合 STS + NLI 两阶段声明核验，输出信任分与逐句证据
- LangChain/LlamaIndex/Haystack/LangGraph 适配器，3 行接入
- 内置 Web 仪表盘、OpenTelemetry 导出与告警通知
- 核心无向量库与 LLM 依赖，字符串进、核验结果出

## 适用场景

- 给 RAG 问答系统检测回答中的幻觉声明
- 生产环境通过仪表盘和告警监控回答信任分
- 将核验 trace 导出到 Jaeger/Grafana 等可观测平台

## 场景标签

`RAG` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L18: Detect hallucinations in LLM-generated responses. LongTracer verifies every claim against source documents using hy
> L71: No vector store dependency. No LLM dependency. Just strings in, verification out.
> L177: LongTracer **v0.2.0+** introduces a complete, production-ready observability suite.

## 星数曲线

```mermaid
xychart-beta
    title "ENDEVSOLS/LongTracer 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-12 37 → 2026-12-11 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fc161261cfae` · [字段定义](../../DATASET.md)*
