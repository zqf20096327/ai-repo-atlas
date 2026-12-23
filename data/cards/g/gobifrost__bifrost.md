# gobifrost/bifrost

⭐ 78 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/gobifrost/bifrost) · [官网](https://gobifrost.com) · 个人维护

**面向 Integration Services 的多租户自动化平台**

开源自动化平台，定位 Integration Services 行业：保留 RPA 式的管理抽象层（OAuth 流程、监控、配置、密钥管理），同时用 Python 全语言能力编写工作流，去除传统 RPA 的语法限制。核心机制包括多租户数据隔离、自动 OAuth 刷新、Fernet 加密密钥、动态表单、Git 版本控制与热重载，支持 Docker Compose 自托管，提供 Rewst 迁移插件。面向 MSP 背景从业者与希望构建自动化业务的开发者。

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

- 多租户架构，按组织隔离数据与配置
- Python 编写工作流，OAuth/密钥/监控由平台抽象
- Docker Compose 自托管，含 React 客户端与 FastAPI 后端
- 提供 bifrost:rewst-migration 迁移插件

## 适用场景

- 为多家客户规模化交付集成自动化服务
- 管理多平台的 OAuth 凭证与密钥存储
- 从 Rewst 迁移现有自动化定义

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Bifrost Integrations is an open-source automation platform designed to democratize best-in-class tooling for the em
> L96: - **AI-Assisted Development** - Built for modern AI coding workflows
> L99: - **Self-Hostable** - Run anywhere with Docker Compose

## 星数曲线

```mermaid
xychart-beta
    title "gobifrost/bifrost 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-10", "2026-12-17", "2026-12-23"]
    y-axis "stars" 73 --> 79
    line [74, 75, 76, 77, 78, 78]
```

2026-11-24 74 → 2026-12-23 78（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `68d511a2161f` · [字段定义](../../DATASET.md)*
