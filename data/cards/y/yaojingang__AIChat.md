# yaojingang/AIChat

⭐ 262 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yaojingang/AIChat) · [官网](https://www.liekan.com) · 个人维护 · 中文 README

**自托管企业多站点 AI 智能客服与营销留资系统**

一套自托管全栈中台（Node.js/NestJS + Python FastAPI Monorepo），同时驱动 Shadow DOM 网页悬浮挂件、独立域名双栏对话页与 FAQ 帮助中心三端触点。核心机制包括 pgvector 向量+全文+FAQ 混合召回（Hybrid RAG）、纯客服/营销/双模三种接待模式、置信度护栏与人工无损接管工作台、AI 线索清洗与自动质检、omnidesk CLI 配合 Agent Skill 实现零停机热发布与秒级回滚。模型供应商 API Key 以 AES-256-GCM 加密落库。目标用户是需要多站点客服与获客的企业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三端触点：浮窗挂件、独立对话页、多站点 FAQ 门户，支持浮窗/独立页无缝续聊
- pgvector 混合召回（向量+全文+FAQ）与按场景多模型路由
- 人工接管/交回、AI Copilot 草稿与自动会话质检、AI 线索提取与意向评分
- omnidesk CLI + Agent Skill 支持零停机热发布与秒级回滚

## 适用场景

- 在官网/SaaS/文档站嵌入 AI 客服浮窗并引导访客留电
- 为多个站点分别部署独立域名 FAQ 帮助中心
- 客服团队实时接管 AI 会话并管理营销线索池
- 通过 CLI 对多站点前端与服务端做在线热更新

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L4: > 开源、自托管的企业级多站点 **AI Agent 智能客服、营销获客与人机协同系统**。
> L26: 3. **AI 幻觉难控、人工接管断层**：企业客服既要求回答有据可查，又要求关键时刻人工能无缝介入。**AIChat** 采用 `pgvector` 向量语义检索 + 全文检索 + 已发布 FAQ 联合召回，配备 **Agent
> L55: - **多模型供应商与按场景路由**：后台支持可视化接入 OpenAI 兼容网关、DeepSeek、Anthropic Claude 等多家模型供应商（API Key 采用 **AES-256-GCM** 主密钥加密落库），按「意

## 星数曲线

```mermaid
xychart-beta
    title "yaojingang/AIChat 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 195 --> 268
    line [201, 244, 248, 253, 255, 256, 257, 259, 261, 262]
```

2026-12-21 201 → 2027-01-01 262（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `31fd8732d5eb` · [字段定义](../../DATASET.md)*
