# aveloxis/aveloxis

⭐ 19 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/aveloxis/aveloxis) · [官网](https://aveloxis.readthedocs.io/en/latest/) · 组织维护

**面向开源维护者的大规模社区健康指标采集与分析平台**

Go 编写的开源项目健康分析平台，自称 Augur 的 Go 后继者，由 CHAOSS 联合创始人开发。功能覆盖 CHAOSS 指标、贡献者分析、SBOM 生成与漏洞扫描，数据源为 GitHub 与 GitLab API。架构含 PostgreSQL 数据库（187 张表）、采集调度器、Web GUI（OAuth 登录）与 REST API，支持直接复用已有 Augur 数据库与密钥。需 Go 1.26+、PostgreSQL 14+ 与 API token；提供 Docker Compose/Podman 部署。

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

- CHAOSS 指标采集与贡献者分析，支持 GitHub/GitLab
- SBOM 与漏洞/许可证扫描（集成 ScanCode）
- 兼容已有 Augur 数据库与 worker 密钥，四命令即可开始采集
- Docker Compose/Podman 一键起 5 容器：postgres/migrate/serve/web/api

## 适用场景

- 批量采集多个开源仓库的贡献与健康指标
- 为既有 Augur 部署做数据迁移与并行采集
- 生成仓库 SBOM 并扫描许可证与漏洞

## 场景标签

 · 领域:开发者工具/开源健康分析

## 证据(README 行号)

> L3: **Open source community health analytics at fleet scale — the Go successor to Augur, built by CHAOSS co-founders**, 
> L15: Read about the way Claude Code was used to create Aveloxis

## 星数曲线

```mermaid
xychart-beta
    title "aveloxis/aveloxis 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-16", "2027-01-01"]
    y-axis "stars" 18 --> 21
    line [19, 20, 19, 19]
```

2026-12-03 19 → 2027-01-01 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `10d0e84552be` · [字段定义](../../DATASET.md)*
