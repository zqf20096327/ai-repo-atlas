# corpdock-ai/corpdock

⭐ 474 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/corpdock-ai/corpdock) · 组织维护 · 中文 README

**中小企业的自托管 AI Agent 办公工作台**

用 Go + React 构建的开源企业 Agent 工作台，集成知识库检索问答、断网沙箱执行、MCP Server、飞书/钉钉/企业微信三端群聊接入与 Web 工作台。以 Docker Compose 单机部署 6 容器运行，内置三级 RBAC、人工确认审批（HITL）、循环轮数上限、预算熔断与 10 大可插拔 Go 接口，模型通过 OpenAI 协议直连多家厂商或本地运行时。README 附六套公开评测集的问答通过率数据与压测结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 飞书/钉钉/企业微信三端融合同一助手，支持 WebSocket/Stream 长连接
- 内置部门 RBAC MCP Server，向 Cursor、Claude Code、Dify 暴露知识库检索
- 10 大 Go 接口可插拔（RAG/解析/精排/存储/沙箱等），可换 LightRAG/RAGFlow/MinerU 等
- 通用人工确认门控（HITL）：技能与写文件/跑脚本工具可配置执行前审批

## 适用场景

- 让员工在企微/飞书群聊里 @助手 查公司制度并带原文出处
- 财务等涉密场景断网本地模型部署，数据不出内网
- 给部门配月度 AI 预算，超额自动降级到更便宜的模型
- Agent 写文件/跑脚本前推送审批卡片由人工放行

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L2:  CorpDock 企坞：面向 100 人以下中小企业的轻量开源企业级 AI Agent 办公工作台，单机 Docker 3 分钟部署，融合知识库、断网沙箱、MCP 与飞书/钉钉/企业微信三端办公群
> L5:  CorpDock（企坞）— 专为中小企业打造的轻量开源企业级 AI Agent 工作台
> L114: - **通用人工确认门控（Universal HITL）**：像给 AI 装上“银行 U 盾”——不只外部 MCP，连**单个技能（`SKILL.md`）**与**内置写文件/跑脚本工具**都能配置执行前暂停审批；确认卡片直观展

## 星数曲线

```mermaid
xychart-beta
    title "corpdock-ai/corpdock 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 134 --> 549
    line [168, 184, 192, 200, 207, 280, 515, 474]
```

2026-12-16 168 → 2026-12-23 474（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c1c6ce620c26` · [字段定义](../../DATASET.md)*
