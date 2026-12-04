# OWASP/wrongsecrets

⭐ 1,482 · HTML · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/OWASP/wrongsecrets) · [官网](https://owasp.org/www-project-wrongsecrets/) · 组织维护

**面向安全从业者的密钥泄露攻防练习应用（70+ 挑战）**

OWASP 旗下的密钥管理教学游戏：仓库内含故意不安全存放的代码与配置文件，用户通过工具与技术解出隐藏的密钥挑战，覆盖 Docker、Kubernetes/Minikube、AWS/GCP/Azure 云环境及 Vault、Keepass 等场景。提供 Heroku 在线演示、单容器 Docker 本地运行、Minikube 脚本与自建 K8s 等多种部署路径，支持可自定义挑战集的 CTF 模式与 workshop 用途。部分挑战涉及 MCP 服务器（端口 8090）与 Google Service Account 配置。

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

- 70+ 密钥泄露挑战，覆盖代码、配置、容器、云部署多层
- Docker 单容器即可本地运行（no-vault 镜像，端口 8080/8090）
- 提供 Heroku/Render/Railway/Fly/Vercel 多平台部署方案
- 支持 CTF 与 workshop 的可定制挑战集

## 适用场景

- 自学密钥管理的常见错误与检测手法
- 团队安全培训或组织 CTF 活动
- 在 K8s 与云环境中练习密钥存储实践

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L15: Welcome to the OWASP WrongSecrets game! The game is packed with real life examples of how to _not_ store secrets in
> L128: - Port **8090**: MCP server (required for Challenge 60)

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/wrongsecrets 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-12-04"]
    y-axis "stars" 1472 --> 1483
    line [1476, 1477, 1473, 1474, 1476, 1478, 1479, 1480, 1481, 1480, 1482, 1482]
```

2026-11-01 1,476 → 2026-12-04 1,482（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `228b360d4912` · [字段定义](../../DATASET.md)*
