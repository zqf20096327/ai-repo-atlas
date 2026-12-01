# cmdopai/cmdop-djangocfg

⭐ 23 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/cmdopai/cmdop-djangocfg) · [官网](https://djangocfg.cmdop.ai) · 组织维护

**面向企业应用开发者的类型安全 Django 配置框架**

以 Pydantic v2 模型替换 Django settings.py 的配置框架：启动时校验配置、提供 IDE 自动补全，并内置 TypeScript/Python/Go 客户端生成、Centrifugo WebSocket、gRPC 流、Stripe 支付模块与 8 个企业级应用（认证、工单、CRM、支付等）。AI 相关能力包括面向 AI 助手的 MCP server、Pydantic AI 集成、ChromaDB 向量库与 RAG 支持。支持一行脚本安装、pip 安装，附带 Docker Compose 与 Traefik 生产配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pydantic v2 类型安全配置，启动时校验并支持 IDE 自动补全
- 从 DRF OpenAPI schema 生成 TypeScript/Python/Go 类型化客户端
- 内置 MCP server、Pydantic AI、ChromaDB 向量库与 RAG 支持
- 附带 Stripe 支付引擎与 8 个企业级应用

## 适用场景

- 为 Django 企业项目获得类型安全的配置与启动校验
- 从 DRF API 自动生成前端/后端类型化客户端
- 为 Django 项目接入 Stripe 支付与实时 WebSocket
- 让 AI 助手通过 MCP server 直接读取框架文档

## 场景标签

 · 领域:Web 开发框架

## 证据(README 行号)

> L19: **Django-CFG** is a next-generation Django framework that replaces `settings.py` with **type-safe Pydantic v2 model
> L29: - ✅ **AI-native docs** - First Django framework with MCP server for AI assistants
> L154: **AI Features:**

## 星数曲线

```mermaid
xychart-beta
    title "cmdopai/cmdop-djangocfg 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-30 23 → 2026-12-01 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `9a1e002f6778` · [字段定义](../../DATASET.md)*
