# auth0/agent-skills

⭐ 59 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/auth0/agent-skills) · 组织维护

**给 AI 编码助手装上 Auth0 认证实现技能包**

Auth0 官方发布的 Agent Skills 技能包，供 Claude Code、Cursor、Codex、Gemini CLI、GitHub Copilot 等 40+ 兼容 agent 使用。安装后用户用自然语言请求添加 Auth0 登录时，助手中的 router 读取项目文件（package.json、requirements.txt、build.gradle 等）检测框架，加载对应参考文件并按步骤完成 SDK 安装、认证路由、环境变量配置。覆盖 Web、移动、桌面、API 认证及 MFA、从 Firebase/Cognito/Cupertino 等迁移；早期按 SDK 拆分的多个技能已合并为单一 auth0 技能。需要 Auth0 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- router 读取项目文件自动检测框架并加载对应参考指南
- 覆盖 React/Next.js/Express/Flask/Spring Boot/.NET 等数十种框架
- 支持 Claude Code、Cursor、Codex、Gemini CLI 等 40+ 兼容 agent
- 覆盖 MFA（TOTP/SMS/邮件/push/WebAuthn）与迁移场景

## 适用场景

- 让 AI 编码助手在项目中直接接入 Auth0 登录
- 通过自然语言指令配置受保护路由与 JWT 校验
- 从 Firebase、Cognito、Supabase 等迁移到 Auth0

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: AI agent skills that help coding assistants implement Auth0 authentication correctly. Works with Claude Code, Cursor
> L105: 1. Loads the single `auth0` skill, whose **router** reads your project files (`package.json`, `requirements.txt`, 
> L107: 3. Follows the step-by-step instructions to install the right SDK, create auth routes, configure environment varia

## 星数曲线

```mermaid
xychart-beta
    title "auth0/agent-skills 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-29"]
    y-axis "stars" 53 --> 60
    line [54, 55, 54, 56, 57, 58, 59, 59]
```

2026-10-27 54 → 2026-11-29 59（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dda5f6d10122` · [字段定义](../../DATASET.md)*
