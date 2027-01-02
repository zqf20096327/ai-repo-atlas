# bytedance/OpsHarness

⭐ 23 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bytedance/OpsHarness) · [官网](https://opsharness.org/) · 组织维护

**给编码 agent 做微服务故障根因分析的自进化插件**

OpsHarness 为通用编码 agent（Codex、Claude Code）提供 SRE 排查微服务故障所需的系统知识、33 种诊断方法、可观测性与验证流程：输入时间窗口和症状，agent 编写并运行 Python 查询指标、日志与追踪，输出排序的根因及证据。支持递归自进化（RSI）：用已确认案例评估诊断结果，提出对 playbook/规则/工具的修改，先在隔离副本上回放并通过独立回归集验证后才采纳。模型权重保持不变。以 Git 克隆 + Python 3.11 环境安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 种诊断方法定位异常起点、抽取证据并排序根因
- 递归自进化：修改需通过源案例回放与独立回归集双重验证
- 以 JSON、Markdown 和 OpenTelemetry spans 重建调查轨迹报告
- 基于 OpenRCA 和 RCAEval 六个系统的 A@1 结果表

## 适用场景

- 微服务出现慢查询或故障时让 agent 分析指标/日志/追踪定位根因
- 把已确认的故障结论沉淀为可复用的诊断检查
- SRE 团队积累并验证诊断 playbook

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L3: **A self-evolving root cause analysis (RCA) plugin for general coding agent**
> L7: OpsHarness gives general-purpose coding agents the system knowledge, tools and workflows that site reliability engin
> L9: Give your agent a time window and a symptom. It writes and runs Python against your metrics, logs and traces to dete

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/OpsHarness 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 24
    line [13, 14, 15, 16, 22, 23, 23]
```

2026-12-18 13 → 2027-01-02 23（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `fd534757f194` · [字段定义](../../DATASET.md)*
