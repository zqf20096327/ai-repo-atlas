# emonney/QuickApp

⭐ 1,352 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/emonney/QuickApp) · [官网](https://www.ebenmonney.com/quickapp) · 个人维护

**给开发者提供可被 AI 工具安全扩展的全栈项目基础架构**

Angular 22 + ASP.NET Core 10 的全栈项目模板，预置 OpenIddict/OAuth2 JWT 认证、基于角色与权限的授权、用户/角色管理界面、集中式错误处理与 EF Core 迁移等基础能力。其定位是让 ChatGPT、Copilot、Claude、Cursor 等 AI 编码工具在既有约束内填充业务功能：提供 ai-rules/AI_RULES.md 规则文件、BaseEntity/BaseApiController 等显式模式供提示词引用。限制：仅支持 SQL Server，Visual Studio 2022 无法构建。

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

- 预置 OpenIddict/OAuth2 JWT 认证与刷新令牌处理
- 完整用户/角色管理 UI 与基于策略的授权
- 提供 ai-rules/AI_RULES.md 规则文件供 AI 提示词引用
- git clone 与 Visual Studio 模板两种安装方式

## 适用场景

- 用 AI 工具加速全栈开发但需预置认证与授权逻辑
- 团队项目需要统一的架构约束与代码结构
- 让 AI 在既有模式内填充 CRUD 与业务功能

## 场景标签

 · 领域:Web 开发/项目模板

## 证据(README 行号)

> L8: **A hardened full-stack foundation designed to be safely extended by AI.**
> L10: QuickApp is an opinionated Angular 22 + ASP.NET Core 10 starter that solves the *boring, fragile, and security-sens
> L136: - ✅ Guardrails instead of scaffolding

## 星数曲线

```mermaid
xychart-beta
    title "emonney/QuickApp 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-12", "2026-12-28"]
    y-axis "stars" 1351 --> 1354
    line [1353, 1352, 1352]
```

2026-11-29 1,353 → 2026-12-28 1,352（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `83bf4a55ff32` · [字段定义](../../DATASET.md)*
