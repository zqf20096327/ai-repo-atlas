# gobifrost/bifrost

⭐ 78 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/gobifrost/bifrost) · [官网](https://gobifrost.com) · 个人维护

**面向 MSP/集成服务的多租户自动化开发平台**

用 Python 编写工作流的开源自动化平台，保留 RPA 类工具的管理层抽象（OAuth 刷新、监控、配置、密钥加密存储），同时以完整编程语言能力替代其语法限制；核心架构为多租户，含组织级数据隔离、动态表单、可复用集成模块（NinjaOne/HaloPSA/Pax8/Microsoft CSP）。技术栈为 FastAPI + PostgreSQL + Redis + React，Docker Compose 一键启动，支持热重载、Git 版本管理与 Sigstore 签名验证；附带从 Rewst 迁移定义的插件。面向 MSP 从业者与集成服务供应商。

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

- 多租户架构：组织级数据隔离与全局/组织级功能作用域
- OAuth 自动刷新、Fernet 加密密钥管理与集中连接管理
- Python 原生工作流与热重载，Git 版本控制
- 提供 bifrost:rewst-migration 迁移插件与 Zero Trust 权限检查

## 适用场景

- 为多个客户构建可复用的集成模块而无需重复部署
- 托管企业间 SaaS 平台（PSA/Pax8/CSP）间的自动化流程
- 自助托管一套带密钥与凭据管理的自动化平台
- 借助 AI 编码工具以自然语言辅助编写工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Bifrost Integrations is an open-source automation platform designed to democratize best-in-class tooling for the em
> L96: - **AI-Assisted Development** - Built for modern AI coding workflows
> L122: - **Scheduler and Worker** - Executors that run workflows and agent runs

## 星数曲线

```mermaid
xychart-beta
    title "gobifrost/bifrost 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-17", "2027-01-02"]
    y-axis "stars" 75 --> 79
    line [76, 77, 78, 78]
```

2026-12-04 76 → 2027-01-02 78（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3038a58cd4fd` · [字段定义](../../DATASET.md)*
