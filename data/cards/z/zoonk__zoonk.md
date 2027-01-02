# zoonk/zoonk

⭐ 163 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zoonk/zoonk) · [官网](https://zoonk.com) · 组织维护

**面向想学但不知从何学起者的 AI 学习应用**

开源学习应用：根据用户想学的主题生成学习计划，并以短小的互动课程进行教学。计划与课程等内容生成通过 Vercel AI Gateway 完成，可用 Zoonk 的 Vercel 团队账号接入，或自行配置 AI_GATEWAY_API_KEY。技术栈为 Next.js monorepo（pnpm），依赖本地 PostgreSQL，未配置的服务默认关闭、无需环境变量即可本地运行；带登录码本地邮箱、i18n、E2E 测试等开发流程，另为 Codex/Claude Code 等 agent 提供工作树自动初始化配置。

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

- 生成学习计划并以短互动课程教学，内容由 AI Gateway 生成
- 无环境变量即可本地运行：本地默认值+登录码投递本地邮箱，未配置服务自动关闭
- 为 Codex、T3 Code、Claude Code 提供工作树自动 setup 的 agent 集成配置
- pnpm monorepo 带静态检查、类型检查、Vitest/Playwright 测试与 i18n 流程

## 适用场景

- 想学一个新主题但不知道从哪里开始时，让应用生成学习路径
- 以互动小课逐步学习，而不是面对整块教材
- 开发者本地自托管运行并自行配置 AI 网关密钥

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L5:  Zoonk builds you a study plan and teaches you in short, interactive lessons.
> L27: No environment variable is required: the apps use local defaults, sign-in codes land in the local mailbox, and serv

## 星数曲线

```mermaid
xychart-beta
    title "zoonk/zoonk 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 157 --> 164
    line [159, 158, 159, 160, 161, 162, 163, 163]
```

2026-12-04 159 → 2027-01-02 163（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `8c8632a84dfd` · [字段定义](../../DATASET.md)*
