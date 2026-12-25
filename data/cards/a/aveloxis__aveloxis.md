# aveloxis/aveloxis

⭐ 19 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aveloxis/aveloxis) · [官网](https://aveloxis.readthedocs.io/en/latest/) · 组织维护

**面向开源维护者的社区健康与贡献者指标分析平台**

以 Go 实现的开源社区健康分析工具，定位为 Augur 的后继者：对 GitHub 与 GitLab 仓库采集 CHAOSS 指标、贡献者分析、SBOM 与漏洞扫描，提供 Web GUI、REST API 与采集调度器。运行需要 Go 1.26+、PostgreSQL 14+、git 及平台 API token；OAuth 登录为 Web 视图的前置条件，无登录则无可用功能。支持源码构建、Docker/Podman Compose 部署，可复用现有 Augur 数据库并自动建 187 张表。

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

- 采集 CHAOSS 指标、贡献者分析、SBOM 与漏洞扫描（GitHub/GitLab）
- 提供 Web GUI、采集监控面板与 REST API 三个界面
- 兼容现有 Augur 数据库，迁移创建 187 张表且可重复执行
- 支持 Docker Compose / Podman Compose 五容器部署

## 适用场景

- 为组织内多个开源仓库批量采集社区健康指标
- 接入现有 Augur 数据库快速迁移继续采集
- 生成依赖 SBOM 并做供应链漏洞扫描
- 通过 Web GUI 建组、添加仓库并可视化对比

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Open source community health analytics at fleet scale — the Go successor to Augur, built by CHAOSS co-founders**, 
> L19: Copyright © 2026 University of Missouri, Sean Goggins, and Derek Howard. This software is possible through the supp
> L21: ## Requirements

## 星数曲线

```mermaid
xychart-beta
    title "aveloxis/aveloxis 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-16", "2026-12-25"]
    y-axis "stars" 18 --> 21
    line [19, 20, 19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `530f4091d4f8` · [字段定义](../../DATASET.md)*
