# hasnaintypes/lawbotics

⭐ 30 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hasnaintypes/lawbotics) · [官网](https://lawbotics.vercel.app) · 个人维护

**面向小型律所与独立律师的 AI 合同审查工作区**

LawBotics 定位为面向小型律所与独立律师的合同审查 SaaS 平台，提供有据可依的审查、playbook 与案件管理；README 明确声明其并非法律建议机器人。代码层面它是一个 pnpm/Turbo 管理的单租户 monorepo：包含营销站、登录后产品应用与文档站三个 Next.js 表面，Better Auth + Drizzle 的认证与 Postgres 数据层、Hono + oRPC 的类型安全 API 与共享 shadcn/ui 组件库，并给出本地启动、环境变量与部署说明。注意：仓库整体为专有许可，非开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向小型律所/独立律师的合同审查与案件管理工作区（依据描述）
- pnpm + Turbo monorepo：三个可部署应用与共享包
- Better Auth + Drizzle 的完整认证栈（邮箱验证、密码重置）
- README 声明单租户设计，多租户需自行改造

## 适用场景

- 小型律所搭建合同审查与案件管理平台
- 以此 monorepo 模板启动 Next.js + Hono + Drizzle 项目
- 需要带邮箱验证生产门控的认证方案参考

## 场景标签

`代码审查` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L3:  Proprietary SaaS platform.
> L108: Proprietary. All rights reserved. This is not free or open-source software — see the LICENSE file for details. No 

## 星数曲线

```mermaid
xychart-beta
    title "hasnaintypes/lawbotics 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2027-01-01 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `4c3fe18eb9ce` · [字段定义](../../DATASET.md)*
