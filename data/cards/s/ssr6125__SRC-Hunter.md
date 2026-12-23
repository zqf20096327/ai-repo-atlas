# ssr6125/SRC-Hunter

⭐ 10 · Python · NOASSERTION · 推送 2026-07-08 · [GitHub](https://github.com/ssr6125/SRC-Hunter) · 个人维护 · 中文 README

**给授权安全测试者的 LLM 自主挖掘与审核平台**

面向 SRC 漏洞挖掘与渗透测试的自动化平台，单进程部署（FastAPI + SQLite 托管前端）。核心机制：FOFA 资产搜集与优选、ReAct 自主渗透 Worker 自行决定打法、多 Worker 分工协作、LLM 产出候选漏洞并按规则过滤、质量闸与跨任务去重、经验回流情报库。配套安全护栏：审批闸、预算核算、限速、SSRF 防护与脱敏。需自备 OpenAI 兼容大模型 API Key 与 FOFA Key，当前处于 beta 测试阶段，采用非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ReAct 自主渗透 Worker，配置 bash/http_request/read_file/write_file/web_fetch 工具集
- FOFA 资产搜集与 LLM 指纹总结批量圈定同款系统
- 质量闸 + AI 复核 + 跨任务指纹去重三道关，情报跨任务回流
- 审批闸、预算治理、限速、SSRF 出网防护等安全护栏

## 适用场景

- 在授权范围内批量挖掘 SRC 目标漏洞并导出报告
- 通过 FOFA 圈定同指纹系统做批量验证
- 沉淀指纹、端点、凭证、打法形成跨任务情报库

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: > **AI 驱动的自动化 SRC / 渗透测试辅助平台** —— 单进程部署（SQLite + FastAPI 托管前端）。
> L22: SRC Hunter 是在该设计理念之上独立实现的一套自动化平台，围绕「**LLM 自主决策 + 工程化治理**」重新组织了任务编排、自主 Worker、质量研判、安全护栏与情报沉淀等能力。
> L56: |自主渗透 Worker|类 Claude Code 的 ReAct 自主 Agent，自行决定打法并产出报告|`worker/agent.py`|

## 星数曲线

```mermaid
xychart-beta
    title "ssr6125/SRC-Hunter 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `55b6ab6f91ae` · [字段定义](../../DATASET.md)*
