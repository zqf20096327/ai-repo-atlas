# OWASP/wrongsecrets

⭐ 1,489 · HTML · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/OWASP/wrongsecrets) · [官网](https://owasp.org/www-project-wrongsecrets/) · 组织维护

**密钥管理错误用法的教学挑战游戏，供开发者练习发现泄露的 secrets**

OWASP 旗下的安全练习应用：仓库内置故意不安全配置的代码与配置文件，将真实与伪造的 secrets 藏于源码、容器与云部署中，形成 0-80+ 号挑战供用户解题。提供多种运行路径：Docker 单容器、Heroku/Render/Railway/Fly/Vercel 托管、Minikube/Kubernetes 与云环境（AWS/GCP/Azure）挑战，并支持 workshop/CTF 定制题集。需注意 Docker 部署不含 Vault 类挑战；公开部署应视为脆弱训练靶场，勿放真实凭据。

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

- 挑战覆盖源码、配置文件、Docker 容器与云部署中的 secrets 泄露方式
- 支持 Docker、K8s/Minikube、AWS/GCP/Azure 多级部署形态
- 提供 Heroku 在线演示环境与一键部署（Render/Railway/Fly/Vercel）
- 支持 workshop/CTF 场景的定制挑战集

## 适用场景

- 练习识别应用中意外暴露的凭据与密钥
- 团队安全培训或组织 CTF 竞赛
- 对照检查自身项目的 secrets 管理策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L15: Welcome to the OWASP WrongSecrets game! The game is packed with real life examples of how to _not_ store secrets in
> L128: - Port **8090**: MCP server (required for Challenge 60)
> L130: **📝 Note on Challenge 62 (Google Drive MCP):**

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/wrongsecrets 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 1481 --> 1490
    line [1482, 1483, 1484, 1485, 1484, 1485, 1486, 1487, 1488, 1489, 1489]
```

2026-12-04 1,482 → 2027-01-02 1,489（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `3776188a1c31` · [字段定义](../../DATASET.md)*
