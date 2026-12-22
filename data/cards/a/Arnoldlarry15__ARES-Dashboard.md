# Arnoldlarry15/ARES-Dashboard

⭐ 19 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Arnoldlarry15/ARES-Dashboard) · [官网](https://ares-dashboard-mauve.vercel.app) · 个人维护

**面向安全团队的 AI 红队对抗测试运营与审计控制台**

面向企业安全团队、AI 安全研究者与治理项目的红队运营平台：以攻击清单（manifest）构建、红队行动（campaign）管理、OWASP LLM Top 10/MITRE 框架对齐与证据导出为核心工作流。支持基于角色的访问控制（RBAC）、追加式审计日志、多租户隔离与团队工作区，并提供可选的 AI 场景生成（Gemini）与无需外部 API key 的静态演示模式。部署方式为 Vercel 一键部署或本地 Node.js + PostgreSQL/pgvector 开发环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多框架对齐：OWASP LLM Top 10、MITRE ATLAS、ATT&CK
- 企业治理功能：Auth0 OAuth2/OIDC 认证、服务端 RBAC、追加式审计日志、多租户隔离
- 攻击清单三步构建与可执行 JSON 导出，支持 CI/CD 集成与版本控制
- 可选 AI 动态载荷生成（Gemini/OpenAI/Claude/本地 OpenAI 兼容端点），内置无 key 演示模式

## 适用场景

- AI 产品上线前按 OWASP LLM Top 10 做注入/越狱/数据泄露测试并留存证据
- 为 SOC 2 等合规审计导出时间戳化的红队测试记录
- 分布式红队按角色分工协作并追踪团队活动
- 把攻击清单以 JSON 形式接入部署流水线做持续安全测试

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L4: ARES is an AI Red Team Operations Dashboard for planning, executing, and auditing structured adversarial testing of 
> L10: The system supports role-based access control, audit logging, persistent campaign storage, and optional AI-assisted
> L219: 1. **Required software**: Node.js `^24.15.0` (Node 24 LTS), npm, Git, and Docker Desktop (for local PostgreSQL + `

## 星数曲线

```mermaid
xychart-beta
    title "Arnoldlarry15/ARES-Dashboard 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-23 18 → 2026-12-22 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `954673edc7ee` · [字段定义](../../DATASET.md)*
