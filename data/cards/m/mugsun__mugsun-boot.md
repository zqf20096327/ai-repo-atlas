# mugsun/mugsun-boot

⭐ 31 · Java · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mugsun/mugsun-boot) · [官网](https://docs.mugsun.com/boot/) · 组织维护 · 中文 README

**给企业开发者的 Spring Boot 4 模块化后端底座：权限、多租户、GIS、AI 一体**

基于 JDK 21、Spring Boot 4.1 与 Jackson 3 的模块化单体企业后端，含 5 个 Maven 模块。核心覆盖 RBAC 权限、多租户 Fail-Closed 隔离、工作流、低代码代码生成与开放平台；GIS、埋点分析、AI 三个模块支持 Maven Profile 构建期裁剪与运行期环境变量开关。主库维护 PostgreSQL/MySQL/达梦/openGauss/Oracle/SQL Server 六方言单基线 Flyway 迁移，安全底座为 SM2/SM3/SM4 国密与 Argon2id。Docker Compose 三命令启动，另提供 Helm Chart 与多架构镜像。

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

- 一套代码适配六大数据库方言的单基线 Flyway 迁移
- GIS/埋点/AI 模块支持构建期 Profile 裁剪与运行期开关
- SM2/SM3/SM4 国密底座与防篡改审计哈希链
- Python 脚手架一键改写包名并裁剪模块生成独立工程

## 适用场景

- 搭建带多租户与按钮级权限的企业管理后台
- 信创环境下适配达梦、openGauss、人大金仓数据库
- 在自有后端中按需启用 GIS 或 AI 知识库模块
- 低代码方式从表结构生成前后端代码

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9:  基于 JDK 21、Spring Boot 4.1 与 Jackson 3 的模块化企业级后端：六库方言单基线 Flyway、SM2/SM3/SM4 国密安全底座，以及可插拔 AI / GIS / 埋点模块。
> L149: |AI 平台（可选）|多模型接入、应用编排、pgvector 知识库与 OpenAI 兼容对话接口；业务代码可直接注入 `ChatClient.Builder`（见 Spring-AI 接入）。|
> L51: - **单可执行 JAR 模块化单体**：全仓 **5 个 Maven 模块**（`1,001` 个主源类、`119` 个 REST 控制器、`1,964` 个测试方法）；**GIS、埋点分析、AI** 既支持打包期按 Maven

## 星数曲线

```mermaid
xychart-beta
    title "mugsun/mugsun-boot 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 33
    line [3, 30, 31]
```

2026-12-30 3 → 2027-01-01 31（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6970f6e6bff0` · [字段定义](../../DATASET.md)*
