# IanuaIDP/ianua

⭐ 28 · Rust · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/IanuaIDP/ianua) · [官网](https://ianuaidp.github.io/ianua/) · 个人维护

**自托管身份提供者与零信任网关，统一治理人员与 AI 代理访问**

Rust 后端与 Next.js 仪表盘组成的自托管 IAM 平台：提供密码/通行密钥/MFA 登录、OIDC/SAML 单点登录、OAuth2/SCIM/LDAP，并在应用前部署网关逐请求做身份判定与策略裁决，失败即拒绝并记录。AI 相关部分为给每个 agent 独立密钥对与可收窄的借用权限，支持消费上限、人工审批与任务中断。通过 Docker Compose 或 Kubernetes 运行，代码 2026 年 11 月公开，尚无 tagged release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 网关逐请求鉴别调用方并向平台请求策略裁决，缺答/超时视为拒绝
- 每个 AI agent 拥有独立密钥对与可收窄的借用权限，支持消费上限与人工审批
- 工作流构建器集成 27 个外部服务，运行权限以所属人为上限
- 多租户隔离，各自拥有用户、角色、组与审计日志

## 适用场景

- 为自己的应用和 API 统一接入登录与授权
- 给内部 AI 助手分配独立身份并限制其可用权限
- 员工离职后自动切断其借出给 agent 的访问
- 在私有网络内部署连接器而无需开放端口

## 场景标签

 · 领域:基础设施/身份与访问管理

## 证据(README 行号)

> L11: Ianua: sign-in, a gateway in front of your apps, and limits for AI agents, on your own servers. People and AI agent
> L49: |AI agents|Each agent has its own key pair and borrowed access that can only get narrower. Add a spending cap or a 
> L55: Ianua is young. The code became public in November 2026 and there is no tagged release yet, so expect changes betwe

## 星数曲线

```mermaid
xychart-beta
    title "IanuaIDP/ianua 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 6 --> 30
    line [8, 10, 15, 18, 20, 21, 23, 24, 26, 27, 28, 28]
```

2026-11-20 8 → 2026-12-19 28（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e25ea9dadb22` · [字段定义](../../DATASET.md)*
