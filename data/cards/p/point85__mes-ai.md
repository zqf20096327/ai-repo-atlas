# point85/mes-ai

⭐ 10 · Python · 推送 2026-12-09 · [GitHub](https://github.com/point85/mes-ai) · [官网](https://point85.github.io/mes-ai/) · 个人维护

**面向制造执行系统定制与部署的开源 MES 框架**

以 FastAPI 服务器为核心、多个 Vite 前端客户端为界面的开源 MES 框架，面向需要按自身工厂流程调整工作流与集成的团队及 Forward Deployed Engineers。支持 ISA-95 风格制造工作流，通过插件模型扩展站点特定逻辑，提供设计时配置、运行时 WIP 执行、库存事务、ERP/设备模拟器等六个客户端；通过原生 SDK bridge sidecar 以 gRPC 接入 Java/C++/C#/Go SDK 类工业系统。支持 PostgreSQL/SQL Server/Oracle，可运行于 Linux/macOS/Windows。项目本身作为 AI 辅助软件交付的实验开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件框架可贡献 REST 端点、事件处理器、设备行为与派发策略
- 原生 SDK bridge sidecar 模式经 gRPC 接入 Kafka、OPC-UA、historian 等专有 SDK
- 六个 Vite 客户端覆盖设计时、运行时、库存、ERP 与设备模拟
- 支持 PostgreSQL、SQL Server、Oracle，Alembic 管理 schema 演进

## 适用场景

- 为特定工厂流程定制 MES 工作流与集成
- 在没有真实 ERP/设备的环境下用模拟器做开发与集成测试
- 通过扫描客户端在车间执行 WIP 与库存事务

## 场景标签

 · 领域:工业软件/制造执行系统

## 证据(README 行号)

> L3: MES AI is an open-source Manufacturing Execution System framework for teams that want to tailor MES workflows, integ
> L23: MES AI is built around a FastAPI server, multiple Vite-based web clients, and a plugin-oriented extension model. Th
> L163: MES AI was developed as an experiment in AI-assisted software delivery for industrial applications. The goal was t

## 星数曲线

```mermaid
xychart-beta
    title "point85/mes-ai 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `55315d4869af` · [字段定义](../../DATASET.md)*
