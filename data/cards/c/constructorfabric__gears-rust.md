# constructorfabric/gears-rust

⭐ 47 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/constructorfabric/gears-rust) · [官网](https://www.constructorfabric.org) · 组织维护

**面向 XaaS 供应商的多租户 Rust 框架与中间件**

由 Constructor Fabric Foundation 用 Rust 开发的模块化 XaaS 框架与中间件，提供可组合的库、领域组件与 API，内置纵深防御安全、多租户与细粒度访问控制。分为 Core（API 网关、认证授权、账户管理）、Serverless（函数、工作流）与 GenAI（聊天、检索、提示编排）三类 gear。定位为库集合而非开箱即用服务，供应商自行组合并决定部署位置（边缘到 Kubernetes）。通过 rustup 安装 Rust/Cargo 后用 make/cargo 构建，支持 MariaDB/PostgreSQL/SQLite/内存数据库，Windows 提供 Python 脚本替代 make。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层 gear 层级：Toolkit / Core gears / Service gears
- 每个 API 处理器默认强制认证、授权与租户隔离
- cargo gears lint 架构 lint 在编译期执行设计规则
- 支持 FIPS 140-3 加密模块路由（实验性）

## 适用场景

- 作为 XaaS 产品的多租户基础框架组合自建服务
- 在边缘、裸金属或 Kubernetes 上部署多层级服务
- 构建带聊天、检索与提示编排的 GenAI 能力模块

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L8: **Gears** is a secure, modular XaaS framework and middleware, developed in Rust by the Constructor Fabric Foundation
> L15: - **GenAI** gears for chat, retrieval, prompt orchestration, and related AI capabilities.
> L10: Gears is not a ready-to-use service. Instead, it is a set of well-integrated libraries that XaaS vendors can compos

## 星数曲线

```mermaid
xychart-beta
    title "constructorfabric/gears-rust 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-27", "2026-12-19"]
    y-axis "stars" 46 --> 49
    line [48, 47, 48, 47, 47]
```

2026-11-02 48 → 2026-12-19 47（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3c411084049e` · [字段定义](../../DATASET.md)*
