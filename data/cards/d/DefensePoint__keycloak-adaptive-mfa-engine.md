# DefensePoint/keycloak-adaptive-mfa-engine

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/DefensePoint/keycloak-adaptive-mfa-engine) · 组织维护

**Keycloak 本地化风险评估引擎：实时评分登录风险并返回分级 MFA 决策**

面向 Keycloak 的自适应多因子认证风险引擎，以 FastAPI 微服务运行，对每次登录按 19 个可配置信号（不可能旅行、VPN/代理检测、设备指纹、行为聚类、时间异常等）用本地 ML（K-Modes、DBSCAN、直方图时间画像）评分，返回 1-4 风险等级驱动 Keycloak 流程中的 step-up MFA。依赖 PostgreSQL 与 Redis，IP 情报以内置本地数据文件提供，认证路径无出站请求。Docker Compose 一键启动完整五服务栈；SPI 插件与 Admin UI 属于另外两个仓库，仅修改时需 JDK/Maven 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个可配置风险信号与本地 ML 推理（K-Modes/DBSCAN/时间画像）
- 返回 1-4 风险等级，映射的 step-up 动作由 Keycloak realm 配置决定
- IP 地理与 VPN/Tor 检测使用镜像内置数据文件，无需 API key、无出站请求
- 提供 REST 端点 POST /decision 与 POST /auth_context，按 realm 配置权重与黑白名单

## 适用场景

- 为政府或隔离网络中的 Keycloak 部署提供离线自适应认证
- 按登录风险评估自动要求 TOTP 或邮件 OTP 的 step-up 验证
- 审计场景下追踪每个风控决策的信号贡献与判定规则
- 多节点高可用 Keycloak 集群配合引擎副本部署

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Adaptive MFA is a production-grade adaptive authentication engine for Keycloak. It evaluates login risk in real time
> L44: - **Local ML inference** — K-Modes, DBSCAN, and histogram-based time profiling run on-premise
> L72: The engine is a FastAPI microservice. It connects to PostgreSQL by default (event history) and Redis (distributed m

## 星数曲线

```mermaid
xychart-beta
    title "DefensePoint/keycloak-adaptive-mfa-engine 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-10-19", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 6 --> 12
    line [7, 8, 10, 11, 11]
```

2026-10-18 7 → 2026-12-12 11（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `5a79a7e7abb6` · [字段定义](../../DATASET.md)*
