# zoonk/zoonk

⭐ 161 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zoonk/zoonk) · [官网](https://zoonk.com) · 组织维护

**把学习目标转化为每日学习计划与课程的 AI 应用**

用户用自然语言描述学习目标，应用按截止日期生成逐日计划，包含课程、练习与复习内容；生成类功能通过 Vercel AI Gateway 调用，可使用 Zoonk 团队通道或自行配置 AI_GATEWAY_API_KEY。仓库为 monorepo 形式的 Web 应用（Next.js + PostgreSQL），README 面向本地开发与贡献者，给出环境要求、数据库初始化、多应用启动、测试与 i18n 流程，未提供面向终端用户的部署安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言目标生成逐日学习计划（课程/练习/复习）
- 生成内容经由 Vercel AI Gateway，支持自配 AI_GATEWAY_API_KEY
- pnpm monorepo：本地数据库初始化、E2E 测试、i18n 翻译脚本齐备
- 为 Codex/T3 Code/Claude Code 等 agent 提供worktree 自动化配置

## 适用场景

- 为自己设定一个学习目标并获得按日推进的计划
- 本地运行和参与该学习应用的开发
- 在 PR 上运行预览部署后在手机上验证改动

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  Tell us your goal in your own words. Zoonk plans every day until your date, with lessons, practice and reviews shap
> L25: No environment variable is required: the apps use local defaults, sign-in codes land in the local mailbox, and serv

## 星数曲线

```mermaid
xychart-beta
    title "zoonk/zoonk 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-27", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 156 --> 162
    line [157, 158, 159, 158, 159, 160, 161, 161]
```

2026-11-19 157 → 2026-12-18 161（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `aa11a5dd293a` · [字段定义](../../DATASET.md)*
