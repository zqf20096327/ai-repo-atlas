# smorsic/pacwich

⭐ 71 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/smorsic/pacwich) · [官网](https://pacwich.dev) · 个人维护

**面向 JS/TS monorepo 的零配置工作区脚本编排 CLI 与库**

运行在 Bun、npm、pnpm workspaces 之上的 monorepo 工具：读取各 workspace 的 package.json 构建受影响关系图，支持跨 workspace 批量运行脚本、获取 monorepo 元数据，并通过 verify 功能分析 JS/TS 源码的导入/导出来捕获隐式 workspace 依赖与祖先依赖两类问题。提供全局/本地 CLI 与 TypeScript API 两种使用方式，无需必需配置，可选 pacwich.workspace/project 配置文件。为 bun-workspaces 的延续项目，文档标注对 AI agent 与人类均友好，迁移文档可由 agent 读取辅助。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零必需配置，支持 Bun/pnpm/npm 三种 workspaces
- verify 功能静态分析导入/导出，捕获隐式与祖先 workspace 依赖
- 提供 CLI 与 TypeScript 库 API，支持 bash/zsh/fish 补全
- 为 bun-workspaces 的延续，多数核心代码与测试沿用

## 适用场景

- 跨多个 workspace 批量运行 package.json 脚本
- 在 pre-commit 钩子或 CI 中加入 pacwich verify 检查依赖声明
- 获取 monorepo 元数据并计算受影响包的关系图

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Monorepo tooling that works on top of **Bun**, **npm**, and **pnpm** workspaces. Zero config required. AI-friendly a
> L38: > You can also instruct an agent to read `https://pacwich.dev/intro/bun-workspaces-migration/index.md`

## 星数曲线

```mermaid
xychart-beta
    title "smorsic/pacwich 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29"]
    y-axis "stars" 68 --> 72
    line [69, 70, 69, 70, 71, 71]
```

2026-10-27 69 → 2026-11-29 71（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `40fc9f405cc1` · [字段定义](../../DATASET.md)*
