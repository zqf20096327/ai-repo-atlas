# wufufu770/reArtex

⭐ 30 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/wufufu770/reArtex) · 个人维护 · 中文 README

**面向安全测试人员的 AI 辅助渗透测试与攻击面验证平台**

基于 ARTEX 演进的独立分支，用 Go 单体后端加内嵌 Next.js 前端和 PostgreSQL 构建渗透测试工作流：Main Agent/Planner/Worker 三类运行角色协作推进任务，维护探索图与资产图双图数据模型，覆盖发现管理、漏洞复测、业务行为差异建模、HTTP 流量录制与证据留存。在 Agent 与工具之间设置独立执行控制面，包括范围约束、SoD 审查链、命令拦截与审批门。部署需 PostgreSQL，镜像内置 Playwright 与 Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 与底层工具之间的独立执行控制面（范围约束、SoD 审查、fail-closed 命令拦截、审批留痕）
- 探索图与资产图双图数据模型，任务过程与资产关系可持久化查询
- 支持 Anthropic、OpenAI 请求格式与有序 LLM 配置链故障切换
- MCP/Skills/Playwright 浏览器工具扩展与 HTTP 流量录制代理

## 适用场景

- 在明确授权范围内让 Agent 推进渗透测试任务并留证复核
- 跨任务集中管理资产、漏洞发现与复测结论
- 对已修复漏洞做复测并区分仍可复现/已修复状态

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **一个以安全边界为核心的 AI 辅助渗透测试与攻击面验证平台。**
> L26: 1. **让 Agent 能够推进真实的测试任务。** 将用户目标拆解为可执行意图，由任务运行时协调 Main Agent、Planner 和 Worker 完成分析、工具调用、结果回写和后续规划。
> L103: - 支持 Anthropic、OpenAI Chat Completions 和 OpenAI Responses 等请求格式。

## 星数曲线

```mermaid
xychart-beta
    title "wufufu770/reArtex 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-18", "2026-12-25", "2027-01-02"]
    y-axis "stars" 20 --> 31
    line [21, 28, 29, 30, 30]
```

2026-12-04 21 → 2027-01-02 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `87d60a95aee2` · [字段定义](../../DATASET.md)*
