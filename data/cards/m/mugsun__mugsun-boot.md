# mugsun/mugsun-boot

⭐ 32 · Java · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mugsun/mugsun-boot) · [官网](https://docs.mugsun.com/boot/) · 组织维护 · 中文 README

**企业开发者用 JDK21+Spring Boot 4 模块化后端脚手架**

基于 JDK 21、Spring Boot 4.1 与 Jackson 3 的模块化单体企业后端：内置多租户 RBAC、六数据库方言单基线 Flyway 迁移、SM2/SM3/SM4 国密安全底座、审批工作流、代码生成与低代码表单；GIS、埋点分析、AI 平台为可选模块，支持 Maven Profile 构建期裁剪与环境变量运行期开关。Docker Compose 三条命令即可启动，另提供 GHCR 多架构镜像、Helm Chart 与演示站部署套件。管理后台前端在独立仓库 mugsun-pc。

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

- 六数据库方言单基线迁移：PostgreSQL/MySQL/达梦/openGauss/Oracle/SQL Server，兼容人大金仓
- 国密 SM2/SM3/SM4 全栈与防篡改审计哈希链、Fail-Closed 多租户隔离
- 5 个 Maven 模块按 Profile 裁剪，GIS/埋点/AI 支持运行期开关
- Python 脚手架一键改写 Maven 坐标、根包名并裁剪可选模块

## 适用场景

- 快速搭建带权限与多租户的企业管理后台
- 信创环境下部署支持国产数据库的 Java 后端
- 需要国密加密与审计链的合规系统集成
- 裁剪可选模块生成自有业务工程

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9:  基于 JDK 21、Spring Boot 4.1 与 Jackson 3 的模块化企业级后端：六库方言单基线 Flyway、SM2/SM3/SM4 国密安全底座，以及可插拔 AI / GIS / 埋点模块。
> L51: - **单可执行 JAR 模块化单体**：全仓 **5 个 Maven 模块**（`1,001` 个主源类、`119` 个 REST 控制器、`1,964` 个测试方法）；**GIS、埋点分析、AI** 既支持打包期按 Maven
> L149: |AI 平台（可选）|多模型接入、应用编排、pgvector 知识库与 OpenAI 兼容对话接口；业务代码可直接注入 `ChatClient.Builder`（见 Spring-AI 接入）。|

## 星数曲线

```mermaid
xychart-beta
    title "mugsun/mugsun-boot 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 33
    line [3, 30, 31, 31]
```

2026-12-30 3 → 2027-01-02 31（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6b3a242d0a41` · [字段定义](../../DATASET.md)*
