# vibestackdev/vibe-stack

⭐ 10 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/vibestackdev/vibe-stack) · [官网](https://vibestack0.gumroad.com/l/vibe-stack) · 个人维护

**带 29 条架构规则的 Next.js 15 + Supabase 样板，约束 AI 编码助手**

一个 Next.js 15 + React 19 + Supabase + TypeScript 样板工程，核心是 .mdc 格式的架构规则文件，Cursor 打开后自动生效，用于约束 AI 编码助手生成的代码模式（如强制 getUser() 验证 JWT、禁止同步 params、强制 RLS）。开源部分含 5 条规则与可用认证流程；完整 29 条规则、MCP 服务器配置、Stripe 样板等以 $29-$149 分层付费提供。面向使用 Cursor/Claude Code/Copilot 进行 AI 辅助开发的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 29 条 .mdc 架构规则约束 AI 编码助手输出，Cursor 打开即生效
- 免费层含 5 条规则：认证安全、Next.js 15 params、SSR、组件边界、RLS
- 付费层提供 4 个预配置 MCP 服务器（GitHub/Supabase/Filesystem/Browser）
- 附 AGENTS.md 与 VIBE-CODING.md 三阶段 agentic loop 文档

## 适用场景

- 为 Next.js 15 + Supabase 项目搭建可直接用 AI 助手开发的样板
- 防止 AI 生成已废弃的 auth-helpers 导入和不安全的 getSession() 用法
- 为已有项目单独购买规则包补充架构约束

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: A **Next.js 15 + Supabase boilerplate** with **29 `.mdc` architecture rules** that physically prevent AI coding assi
> L28: Open in **Cursor** and start building. The rules activate automatically — zero configuration.
> L48: - ✅ `AGENTS.md` — AI coding agent instructions for Cursor/Copilot/Claude

## 星数曲线

```mermaid
xychart-beta
    title "vibestackdev/vibe-stack 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `5579993cadea` · [字段定义](../../DATASET.md)*
