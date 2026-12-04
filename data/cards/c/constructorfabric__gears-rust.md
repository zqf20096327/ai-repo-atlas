# constructorfabric/gears-rust

⭐ 47 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/constructorfabric/gears-rust) · [官网](https://www.constructorfabric.org) · 组织维护

**给 XaaS 厂商用 Rust 构建多租户服务的模块化框架与中间件**

由 Constructor Fabric Foundation 用 Rust 开发的 XaaS 框架与中间件，以可组合库的形式提供给厂商构建自己的服务产品，而非可直接运行的成品服务。包含 Core（API 网关、认证授权、账号管理）、Serverless（函数、工作流、事件驱动）与 GenAI（聊天、检索、prompt 编排）三类齿轮组件，内置多租户、纵深防御安全与细粒度访问控制。提供示例服务器、make/cargo 开发命令、YAML 配置与环境变量覆盖，通过 rustup 安装 Rust 后按 SETUP.md 构建。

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

- 三层齿轮体系：Toolkit 库、Core 组件（网关/认证/租户/事件）与 Service 齿轮
- GenAI 齿轮支持聊天、检索与 prompt 编排
- 默认强制认证、授权、租户隔离与范围化数据库访问，编译期 lint 验证
- FIPS 140-3 特性：TLS 经 CMVP 验证的密码模块（AWS-LC/corecrypto/CNG）

## 适用场景

- XaaS 厂商构建多租户 SaaS 产品的基础框架
- 在边缘设备到 Kubernetes 集群间自选部署形态
- 为服务产品添加 GenAI 聊天与检索能力
- 需要合规 FIPS 密码栈的企业级部署

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L8: **Gears** is a secure, modular XaaS framework and middleware, developed in Rust by the Constructor Fabric Foundation
> L15: - **GenAI** gears for chat, retrieval, prompt orchestration, and related AI capabilities.
> L27: 2. **Three-tier gear hierarchy** — *Gears Toolkit* (`libs/` — ToolKit, DB access, error model, API middleware), *Co

## 星数曲线

```mermaid
xychart-beta
    title "constructorfabric/gears-rust 星数(近 8 点)"
    x-axis ["2026-10-18", "2026-10-19", "2026-10-23", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-27", "2026-12-04"]
    y-axis "stars" 44 --> 49
    line [45, 46, 47, 48, 47, 48, 47, 47]
```

2026-10-18 45 → 2026-12-04 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `0b23c92c39d3` · [字段定义](../../DATASET.md)*
