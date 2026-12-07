# OWASP/wrongsecrets

⭐ 1,483 · HTML · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/OWASP/wrongsecrets) · [官网](https://owasp.org/www-project-wrongsecrets/) · 组织维护

**OWASP 出品的 secrets 管理错误用法演示游戏：解题式安全训练**

OWASP 生产级项目，以挑战赛形式提供包含真实与伪造 secrets 的漏洞应用：用户在源码、配置文件、Docker 容器与云部署（AWS/GCP/Azure）中寻找暴露的凭据，学习识别常见 secrets 管理错误。支持 Docker 一键运行、K8s/Minikube 部署、Vault 集成场景，以及在 Heroku/Render/Railway/Fly/Vercel 托管部署；提供可定制挑战集的 CTF 模式。内置 MCP server 用于特定挑战（Challenge 60）。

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

- 73+ 个 secrets 泄露挑战，覆盖代码、配置、容器与云环境
- Docker 一行命令本地运行，并提供 Heroku 在线演示环境
- K8s/Minikube 与 HashiCorp Vault 部署练习场景
- CTF 模式支持可定制挑战集，用于培训/工坊

## 适用场景

- 开展 secrets 管理安全培训或 CTF 比赛
- 自查团队的 secrets 存储策略是否有常见错误
- 本地动手练习 Kubernetes 与 Vault 的 secrets 配置

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L15: Welcome to the OWASP WrongSecrets game! The game is packed with real life examples of how to _not_ store secrets in
> L97: |Practice with cloud secrets|Cloud Challenges|All challenges (0-72)|
> L128: - Port **8090**: MCP server (required for Challenge 60)

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/wrongsecrets 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1472 --> 1484
    line [1473, 1474, 1476, 1478, 1479, 1480, 1481, 1480, 1482, 1483, 1483]
```

2026-11-07 1,473 → 2026-12-07 1,483（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ed468b215b33` · [字段定义](../../DATASET.md)*
