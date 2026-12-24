# bytedance/OpsHarness

⭐ 15 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bytedance/OpsHarness) · [官网](https://opsharness.org/) · 组织维护

**给编码 agent 装上微服务故障根因分析的插件**

OpsHarness 为通用编码 agent（Codex/Claude Code）提供 SRE 排查微服务事故所需的系统知识、诊断工具与工作流：给定时间窗口与症状，agent 编写并运行 Python 查询指标、日志与追踪，输出起因时间、最先故障组件、影响扩散路径及排序后的根因与证据。支持递归自我改进：用已确认事故的反馈提议诊断规则变更，在隔离副本与保留集上回放验证通过后才更新 playbook。需 Python 3.11+，从源码克隆安装。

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
- RSI 机制：反馈学习→回放验证→回归检查后才更新 playbook
- 诊断过程以 JSON/Markdown/OpenTelemetry spans 重建为轨迹报告
- 以技能前缀（$setup/$diagnose 等）挂载到编码 agent

## 适用场景

- 排查微服务线上事故，定位最先故障的组件
- 让编码 agent 对指标/日志/追踪做根因分析
- 把已确认事故的复盘经验沉淀为可复用诊断规则

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A self-evolving root cause analysis (RCA) plugin for general coding agent**
> L7: OpsHarness equips general-purpose coding agents with the system knowledge, diagnostic tools and workflows an SRE use
> L28: - **Claude Code** — run `claude --plugin-dir .`. Use `/ops-harness:setup` for `$setup` and the same prefix for othe

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/OpsHarness 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-18 13 → 2026-12-24 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e8c6634fa4d8` · [字段定义](../../DATASET.md)*
