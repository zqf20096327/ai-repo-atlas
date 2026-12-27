# corpdock-ai/corpdock

⭐ 814 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/corpdock-ai/corpdock) · 组织维护 · 中文 README

**中小企业私有部署的 AI Agent 办公工作台**

面向 100 人以下中小企业的开源 AI Agent 工作台，Go 后端 + React 前端，通过 Docker Compose 单机部署 6 个容器。核心机制：知识库检索与溯源问答（PG17 pgvector 混合检索、部门 RBAC 隔离）、34 项工具的断网沙箱执行、通用人工确认门控（HITL）、飞书/钉钉/企业微信三端群聊接入、内置部门 RBAC MCP Server 与 OpenAI 兼容网关、10 大 Go 接口可插拔替换。要求 Docker 与 Docker Compose 环境，模型调用依赖外部 API Key 或本地 Ollama。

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

- 飞书/钉钉/企业微信三端融合 + Web 工作台四端统一入口
- 通用人工确认门控（HITL），支持执行前修改工具参数与拒绝重规划
- 10 大 Go 接口全链路可插拔（RAG/解析/精排/存储/沙箱/IM）
- 内置部门 RBAC MCP Server 与 OpenAI 兼容 API 网关

## 适用场景

- 让员工在企业群聊里 @助手 查制度、审操作、问知识库
- 用自有服务器私有化部署企业 AI 助手，数据留在内网
- 给部门知识库配权限隔离并做离职资产交接
- 给 Agent 配置循环上限与人工审批控制执行风险

## 场景标签

`多智能体` `AI 助手` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7:  CorpDock 企坞：面向 100 人以下中小企业的轻量开源企业级 AI Agent 办公工作台，单机 Docker 3 分钟部署，融合知识库、断网沙箱、MCP 与飞书/钉钉/企业微信三端办公群
> L117: - **不锁任何模型厂家**：管理后台可视化配置 **DeepSeek、通义千问、智谱 GLM、Kimi、豆包、OpenAI、Claude、Gemini、vLLM 及本地 Ollama**，支持对话主备模型自动故障转移，还能用「
> L121: - **通用人工确认门控（Universal HITL）**：像给 AI 装上“银行 U 盾”——不只外部 MCP，连**单个技能（`SKILL.md`）**与**内置写文件/跑脚本工具**都能配置执行前暂停审批；确认卡片直观展

## 星数曲线

```mermaid
xychart-beta
    title "corpdock-ai/corpdock 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 111 --> 802
    line [168, 184, 192, 200, 207, 280, 515, 474, 588, 618, 681, 745]
```

2026-12-16 168 → 2026-12-27 745（+577）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f07539f37cde` · [字段定义](../../DATASET.md)*
