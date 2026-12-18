# corpdock-ai/corpdock

⭐ 192 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/corpdock-ai/corpdock) · 组织维护 · 中文 README

**面向中小企业的自托管企业级 AI Agent 办公工作台**

以 Go 控制面 + React Web + PostgreSQL pgvector 等 6 容器组成的单机 Docker Compose 工作台，面向 10–100 人团队提供知识库问答（多格式解析、混合检索、原文溯源、部门隔离）、34 项工具的沙箱执行、通用 HITL 审批、上下文压缩与 KV 缓存复用，并通过飞书/钉钉/企业微信与 Web 四端接入；数据与密钥留在企业内网，需自备 Docker 环境与模型 API Key 或本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单机 Docker Compose 部署，6 容器静置约 730 MiB 内存
- 飞书/钉钉/企业微信三端群聊与 Web 工作台融合同一套助手
- 全 OpenAI 协议模型直连（DeepSeek/千问/智谱/Kimi/豆包/OpenAI/Claude/Ollama）与主备容灾
- 通用 HITL 审批卡、循环守卫与 /compact↔/uncompact 上下文压缩

## 适用场景

- 公司内网自建企业 AI 助手，员工在飞书/钉钉/企微群里 @助手 查制度、审操作
- 按部门隔离管理知识库并做溯源问答
- 给部门和员工设月度额度，控制模型调用成本

## 场景标签

`AI 助手` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5:  CorpDock（企坞）— 专为中小企业打造的轻量开源企业级 AI Agent 工作台
> L82: ### 5. 飞书 + 钉钉 + 企业微信三端融合 + 网页工作台 + OpenAI 兼容网关
> L216: ### 10 大 Go 接口全链路可插拔（`server/internal/core/interfaces.go`）

## 星数曲线

```mermaid
xychart-beta
    title "corpdock-ai/corpdock 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 166 --> 194
    line [168, 184, 192]
```

2026-12-16 168 → 2026-12-18 192（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3e7e2aeba7fd` · [字段定义](../../DATASET.md)*
