# chunxiaoxx/nautilus-compass

⭐ 763 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/chunxiaoxx/nautilus-compass) · [官网](https://compass.nautilus.social) · 组织维护 · 中文 README

**AI Agent 的本地长期记忆与可靠性插件层**

面向 Agent 的记忆与可靠性插件，含三大机制：本地 BGE-m3 嵌入的黑盒长期记忆（话语路由分块 + BM25/dense 混合检索）、基于 60 条失败模式锚集的漂移检测（行动前打分）、多 Agent 共享文件上的跨 Agent 契约审计。以 PyPI 包和 Claude Code 插件形式分发，提供 MCP server、A2A adapter、CLI 与云端托管网关；另含 NACRE judge、caliber-bench 等独立评审与基准产物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地嵌入记忆：BGE-m3 + utterance 路由分块与 BM25/dense RRF 混合检索，数据不出本机
- 漂移检测：对每个 prompt 按锚集打分（AUC 0.83，p95 <50ms）
- 跨 Agent 契约：从 handoff 文件推导隐式契约并审计伪闭合/红漂移
- 附带 MCP server、A2A adapter、云端托管网关与 PyPI 包

## 适用场景

- 为 Claude Code 等 MCP 客户端接入本地长期记忆召回
- 多个 Agent 共享文件协作时审计交接契约
- 在 Agent 行动前检测规则漂移风险
- 复现 LongMemEval-S/LOCOMO 记忆检索评测

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **Open-source memory & reliability layer for AI agents.**
> L8: > Plugin for Claude Code / Desktop · Cline · Cursor · Continue.dev · Zed ·
> L120: **3 · Cross-agent contracts + governance.**

## 星数曲线

```mermaid
xychart-beta
    title "chunxiaoxx/nautilus-compass 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 662 --> 1316
    line [1261, 1260, 1261, 1262, 1181, 1184, 1152, 1161, 1175, 1218, 1160, 1168, 1183, 1202, 922, 939, 716, 734, 719, 743, 765, 775, 779, 763, 763]
```

2026-11-27 1,261 → 2026-12-26 763（-498）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `561c89ce55f3` · [字段定义](../../DATASET.md)*
