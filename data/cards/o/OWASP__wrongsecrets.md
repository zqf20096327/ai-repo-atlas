# OWASP/wrongsecrets

⭐ 1,490 · HTML · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/OWASP/wrongsecrets) · [官网](https://owasp.org/www-project-wrongsecrets/) · 组织维护

**面向开发者/安全团队的密钥泄露漏洞练习游戏**

OWASP 旗下的安全练习应用：代码库中故意埋入真实与伪造的密钥，玩家通过解谜式挑战学习密钥管理的常见错误。挑战分为 Docker 基础、Kubernetes/Minikube、云（AWS/GCP/Azure）三层难度，共 70 余关；支持 Heroku、Render、Railway、Fly、Vercel 一键或容器部署，并提供 CTF 模式用于组织比赛或培训。含一个 MCP 服务器端口（8090）服务于 AI 相关挑战（如 Challenge 60 的 Google Drive MCP，需自行配置 Service Account）。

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

- 70+ 个覆盖代码、容器、K8s、云环境的密钥泄露挑战
- Docker 一条命令即可本地运行全部基础挑战
- 提供 Heroku/Render/Railway/Fly/Vercel 多种托管部署途径
- 含 CTF 模式，可定制挑战集用于培训与比赛

## 适用场景

- 自测自己项目的密钥管理是否存在常见泄露方式
- 团队内部举办安全培训或 CTF 比赛
- 在学习 Kubernetes 与云平台时练习 secrets 相关配置

## 场景标签

`网络安全` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L15: Welcome to the OWASP WrongSecrets game! The game is packed with real life examples of how to _not_ store secrets in
> L127: - Port **8080**: Main application (challenges 0-73)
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `2752bada769f` · [字段定义](../../DATASET.md)*
