# oaknational/oak-ai-lesson-assistant

⭐ 36 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/oaknational/oak-ai-lesson-assistant) · [官网](https://labs.thenational.academy) · 组织维护

**Oak 国家学院的教师 AI 备课助手（Aila）开发仓库**

Oak National Academy 的 AI 项目集合，核心为 AI 备课助手 Aila，采用 Turborepo monorepo 组织，包含 NextJS 应用与 aila 等包。README 以内部开发流程为主：pnpm 安装、Doppler 密钥管理、Postgres+pgvector 的 Docker 数据库启动、Jest/Playwright 测试（含带 @openai 标签的真实 API 测试）、Sonar/ESLint/Prettier 等质量工具链，以及基于 conventional commit 的发布流程。README 声明主要面向内部使用，暂不接受外部贡献。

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

- Turborepo monorepo，含 NextJS 应用与 packages/aila 组件
- 使用 Postgres + pgvector 的 Docker 数据库环境
- Playwright 端到端测试，含调用 OpenAI API 的 @openai 标签测试
- Sonar/ESLint/Prettier/Dependency Cruiser 质量工具链

## 适用场景

- 研究 Oak 备课助手 Aila 的实现结构
- 复用其 monorepo 工程化与测试组织方式
- 了解教育场景 AI 应用的内部开发流程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: > This project is intended primarily for internal use by Oak National Academy. While the repository is public, there
> L8: Oak AI Lesson Assistant is a project focused on experimenting with AI models and their applications. This repository
> L131: For local agentic failure-injection commands, see packages/aila/src/lib/agentic-system/MANUAL_TESTING.md.

## 星数曲线

```mermaid
xychart-beta
    title "oaknational/oak-ai-lesson-assistant 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-27", "2026-12-28"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-29 35 → 2026-12-28 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `339c071cb5c2` · [字段定义](../../DATASET.md)*
