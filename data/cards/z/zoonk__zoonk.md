# zoonk/zoonk

⭐ 163 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zoonk/zoonk) · [官网](https://zoonk.com) · 组织维护

**输入想学的内容，AI 生成第一课和学习计划**

面向学习者的 AI 学习应用：用户输入想学的主题，应用在几分钟内生成第一课，随后生成完整学习计划。仓库为多应用 monorepo（main/api 等），基于 Next.js 与 PostgreSQL，生成类功能经由 Vercel AI Gateway，可用 Zoonk 的 Vercel 团队接入或自设 AI_GATEWAY_API_KEY。本地无需环境变量即可运行，未配置的服务保持关闭；本地开发含登录码本地邮箱、测试、E2E、i18n 等完整工作流，并为 Codex/T3 Code/Claude Code 提供 worktree 自动初始化脚本。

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

- 输入主题即生成第一课与后续学习计划
- 生成类功能统一走 AI Gateway，支持自带 API key
- 本地默认配置零环境变量即可启动
- 为 Codex/T3 Code/Claude Code 提供 worktree 自动化设置钩子

## 适用场景

- 为任意主题快速生成入门课程和学习计划
- 本地自托管一套 AI 学习应用进行二次开发
- 在云 agent 环境中用脚本一键搭建开发环境

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  Type what you want to learn. Your first lesson is ready in a few minutes, and a study plan follows it.
> L25: No environment variable is required: the apps use local defaults, sign-in codes land in the local mailbox, and serv

## 星数曲线

```mermaid
xychart-beta
    title "zoonk/zoonk 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 157 --> 164
    line [159, 158, 159, 160, 161, 162, 163, 163]
```

2026-12-02 159 → 2026-12-31 163（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `3a4a85cfd9b5` · [字段定义](../../DATASET.md)*
