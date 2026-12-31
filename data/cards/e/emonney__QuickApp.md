# emonney/QuickApp

⭐ 1,352 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/emonney/QuickApp) · [官网](https://www.ebenmonney.com/quickapp) · 个人维护

**供 AI 安全扩展的全栈开发模板：Angular + ASP.NET Core 脚手架**

一个 Angular 22 + ASP.NET Core 10 的全栈起始项目，预置 JWT/OAuth2 认证（OpenIddict）、角色与权限管理、集中式错误处理与统一代码结构，附 ai-rules/AI_RULES.md 规则文件供 AI 工具在提示词中引用。定位为让 ChatGPT/Copilot/Claude/Cursor 等工具在既有约束内填充业务功能。安装需 .NET 10 SDK、Node.js 与 SQL Server（开发可用 LocalDB），支持 git clone 或 Visual Studio 模板两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 OpenIddict/OAuth2 JWT 认证与刷新令牌处理
- 完整用户/角色 CRUD 与基于权限、策略、资源的授权体系
- 附 ai-rules/AI_RULES.md 供 AI 提示词引用既有模式
- Entity Framework Core Code First 迁移与审计跟踪

## 适用场景

- 用 AI 工具加速全栈开发时保证认证与授权逻辑不出错
- 团队需要可预期的架构结构来启动企业项目
- 以既有 CRUD 模式为基础让 AI 添加新实体与界面

## 场景标签

 · 领域:Web 开发模板/脚手架

## 证据(README 行号)

> L10: QuickApp is an opinionated Angular 22 + ASP.NET Core 10 starter that solves the *boring, fragile, and security-sens
> L165: - .NET 10 SDK

## 星数曲线

```mermaid
xychart-beta
    title "emonney/QuickApp 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-31"]
    y-axis "stars" 1351 --> 1354
    line [1353, 1352, 1352]
```

2026-12-02 1,353 → 2026-12-31 1,352（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a977f93b306e` · [字段定义](../../DATASET.md)*
