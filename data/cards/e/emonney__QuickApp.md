# emonney/QuickApp

⭐ 1,352 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/emonney/QuickApp) · [官网](https://www.ebenmonney.com/quickapp) · 个人维护

**给用 AI 工具开发的 Angular/.NET 项目提供安全的全栈脚手架**

Angular 22 + ASP.NET Core 10 的项目模板，预置 JWT 认证（OpenIddict/OAuth2）、用户与角色管理、权限授权、错误处理与日志等基础功能，并提供 ai-rules/AI_RULES.md 规则文件与示例代码供 AI 工具在提示词中引用。README 定位的使用方式是：先克隆模板，再由 ChatGPT、Copilot、Claude、Cursor 等 AI 工具按既有模式补全功能。运行需 .NET 10 SDK、Node.js 与 SQL Server；另有 Visual Studio 模板安装方式，并宣布后继项目 NetForge。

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

- 预置 OpenIddict/OAuth2 JWT 认证、刷新令牌与角色权限管理
- 提供 ai-rules/AI_RULES.md 规则文件供 AI 提示词引用
- BaseEntity/BaseApiController 等固定模式与目录约定
- 提供 Visual Studio Marketplace 模板（VSIX）安装方式

## 适用场景

- 用 AI 工具开发全栈项目时复用现成的认证与授权实现
- 团队需要统一的项目结构与授权策略模式
- 让 AI 按既有 CRUD 模式新增实体与界面

## 场景标签

 · 领域:Web 开发/项目模板

## 证据(README 行号)

> L10: QuickApp is an opinionated Angular 22 + ASP.NET Core 10 starter that solves the *boring, fragile, and security-sens
> L153: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "emonney/QuickApp 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-26"]
    y-axis "stars" 1351 --> 1354
    line [1353, 1352, 1352]
```

2026-11-27 1,353 → 2026-12-26 1,352（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0abc918498dc` · [字段定义](../../DATASET.md)*
