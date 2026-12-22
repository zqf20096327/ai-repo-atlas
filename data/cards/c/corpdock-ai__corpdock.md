# corpdock-ai/corpdock

⭐ 515 · Go · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/corpdock-ai/corpdock) · 组织维护 · 中文 README

**中小企业的私有化部署 AI Agent 办公工作台**

面向 100 人以下中小企业的开源 AI Agent 工作台，以 Docker Compose 单机部署（6 容器，后端 Go 单二进制）。融合知识库 RAG 溯源问答、断网沙箱代码执行、MCP Server 与飞书/钉钉/企业微信三端群聊接入。提供三级 RBAC 部门隔离、通用人工确认审批（HITL）、5 档权限模式、月度预算熔断与 KV 缓存复用。10 大 Go 接口可插拔，内置 40 套评测集与 Web 评测中心。需接入外部模型 API 或本地 Ollama 才可使用。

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

- 飞书/钉钉/企业微信三端融合同一套助手，支持 WebSocket/Stream 长连接
- 全 OpenAI 协议模型直连（DeepSeek/千问/智谱/Kimi/OpenAI/Ollama 等）并支持主备容灾
- 通用 HITL 审批：技能与内置工具执行前暂停确认，卡片可改参数，同步推送三端
- 10 大 Go 接口热插拔：RAG/解析/精排/存储/沙箱/IM 可替换

## 适用场景

- 在飞书/钉钉/企微群里 @助手 查制度、审文件、做知识库问答
- 企业内网私有化部署 AI 助手并做部门权限隔离与离职停权
- 给 Agent 写入操作配置人工审批门控与循环轮数上限
- 运行内置 40 套评测集做跨模型/跨向量 A/B 对比

## 场景标签

`AI 助手` `文档问答` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  CorpDock（企坞）— 专为中小企业打造的轻量开源企业级 AI Agent 工作台
> L131: - **不锁任何模型厂家**：管理后台可视化配置 **DeepSeek、通义千问、智谱 GLM、Kimi、豆包、OpenAI、Claude、Gemini、vLLM 及本地 Ollama**，支持对话主备模型自动故障转移，还能用「
> L142:  - **内置部门 RBAC MCP Server（`POST /api/v1/mcp`）**：基于 Streamable HTTP JSON-RPC 2.0，直接向 Cursor、Claude Code、Dify 等外部工具暴

## 星数曲线

```mermaid
xychart-beta
    title "corpdock-ai/corpdock 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 134 --> 549
    line [168, 184, 192, 200, 207, 280, 515]
```

2026-12-16 168 → 2026-12-22 515（+347）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a13659eedaad` · [字段定义](../../DATASET.md)*
