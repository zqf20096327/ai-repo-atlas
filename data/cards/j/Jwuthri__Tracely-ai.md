# Jwuthri/Tracely-ai

⭐ 1,116 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Jwuthri/Tracely-ai) · [官网](https://tracely-ai.com) · 个人维护

**给 AI agent 团队把生产故障固化为 CI 回归门禁的追踪平台**

Tracely 提供 agent 追踪的观测、评估与 CI 门禁链路：追踪经 OTLP/HTTP 接入，在线评估器（LLM-as-judge 与无模型结构检查）对每次运行打分，失败按结构签名与语义嵌入聚类成 issue；失败 trace 可一键固化为带 fail-to-pass 契约的密封用例，CI 中以录制的工具/LLM fixtures 离线回放，无需 API key 与模型花费。提供 Docker 一键自托管、Railway/Coolify/Floo/EKS 部署路径、告警流画布、judge 校准界面与 MCP 端点。定位为 agent 可观测性与评估工具，面向开发 agent 产品的工程团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生产失败 trace 一键固化为 fail-to-pass 回归用例
- CI 用录制 fixtures 离线回放，无 API key 与模型花费
- 失败按结构签名+语义嵌入聚类，附建议评估器
- 可视化告警流（Slack/邮件/webhook/LLM 步骤）与 judge 校准

## 适用场景

- agent 上线后把真实生产故障转为回归测试挡住 PR
- 按对话/运行/span 级别对 agent trace 做 LLM 评估
- 多 agent 系统的对话回放与可视化排查
- 在合并前用 CI 门禁拦截 agent 质量回退

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **Trace-native CI/CD for AI agents.** Tracely grades every agent trace as it lands, clusters the
> L131: |**CI gates**|`tracely simulate` / `replay` / `gate` + a GitHub Action: commit status, PR comment, non-zero exit|D

## 星数曲线

```mermaid
xychart-beta
    title "Jwuthri/Tracely-ai 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 1115 --> 1121
    line [1120, 1119, 1120, 1117, 1116, 1117, 1118, 1119, 1120, 1118, 1117, 1119, 1118, 1116, 1117, 1116, 1117, 1116]
```

2026-11-27 1,120 → 2026-12-26 1,116（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `79c1ad7bd5f1` · [字段定义](../../DATASET.md)*
