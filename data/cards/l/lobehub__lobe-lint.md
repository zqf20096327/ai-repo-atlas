# lobehub/lobe-lint

⭐ 45 · TypeScript · MIT · 推送 2026-11-01 · [GitHub](https://github.com/lobehub/lobe-lint) · [官网](https://lint.lobehub.com/) · 组织维护

**给 JS/TS 项目一键接入 LobeHub 代码规范套件的工具包**

LobeHub 开源的共享配置集合：ESLint、Prettier、Stylelint、Commitlint、Remarklint、semantic-release 六类配置打包为 npm 包，支持 JavaScript/TypeScript/React/Next.js/Remix/Vite/Expo 技术栈。提供 create-lobe-lint CLI 一条命令检测包管理器与框架并写入配置、安装依赖，也支持手动安装单个配置包；含非交互式 --preset 模式供编码 agent 一步完成设置，另附 AGENTS.md 供 agent 查阅仓库约定。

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

- npx create-lobe-lint 一条命令完成配置写入与依赖安装
- 可整体安装 @lobehub/lint，也可按工具单独安装配置包
- 支持 JS/TS/React/Next.js/Remix/Vite/Expo 等技术栈
- 提供非交互式 setup 与 AGENTS.md，供编码 agent 使用

## 适用场景

- 为新的 JavaScript/TypeScript 项目快速套用统一的 lint 与格式化规范
- 通过 Gitmoji 校验与 semantic-release 自动化版本和 changelog
- 让编码 agent 以非交互方式完成项目 lint 配置

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L5: Shared ESLint, Prettier, Stylelint, Commitlint, Remarklint and semantic-release configs from LobeHub, plus the `crea
> L38: - **Agent-friendly** - Non-interactive setup a coding agent can run in one step
> L81: ## 🤖 AI-Powered Development

## 星数曲线

```mermaid
xychart-beta
    title "lobehub/lobe-lint 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-10-29 45 → 2026-12-01 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `c86733833a3f` · [字段定义](../../DATASET.md)*
