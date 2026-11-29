# gobifrost/bifrost

⭐ 75 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/gobifrost/bifrost) · [官网](https://gobifrost.com) · 个人维护

**面向 MSP 的开源多租户自动化集成平台**

面向 Integration Services 行业的开源自动化平台，抽象 OAuth 流程、监控、配置与密钥管理（Fernet 加密），内置多租户数据隔离、动态表单与 Python 工作流、Git 版本管理与热重载。提供 Rewst 迁移插件（rewst-migration）用于提取与迁移既有定义。技术栈为 FastAPI + React + PostgreSQL + Redis，通过 Docker Compose 自托管运行，发布制品以 Sigstore 签名。目标用户为 MSP/集成服务商开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户架构：按组织做数据隔离与功能作用域
- OAuth 自动刷新、密钥管理与集中连接管理
- Python 工作流 + Git 版本控制 + 热重载
- Docker Compose 一键启动客户端/API/数据库/调度器

## 适用场景

- 为多个客户规模化交付自动化服务而无需重复部署代码
- 为 NinjaOne、HaloPSA、Pax8、Microsoft CSP 等平台构建可复用集成模块
- 从 Rewst 迁移既有工作流与集成定义
- 非开发者借助 AI 编码工具编写自动化工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Bifrost Integrations is an open-source automation platform designed to democratize best-in-class tooling for the em
> L22: Bifrost Integrations removes those limitations while preserving the light management layer that makes RPA tools val
> L96: - **AI-Assisted Development** - Built for modern AI coding workflows

## 星数曲线

```mermaid
xychart-beta
    title "gobifrost/bifrost 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-26", "2026-11-29"]
    y-axis "stars" 65 --> 76
    line [66, 68, 71, 72, 73, 74, 66, 75, 74, 75, 75]
```

2026-10-27 66 → 2026-11-29 75（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6c0a5140b00b` · [字段定义](../../DATASET.md)*
