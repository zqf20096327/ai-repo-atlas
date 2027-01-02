# lobehub/lobe-lint

⭐ 45 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lobehub/lobe-lint) · [官网](https://lint.lobehub.com/) · 组织维护

**给 JS/TS 项目一键接入 LobeHub 风格的 lint 与格式化配置**

LobeHub 开源的共享配置集合，覆盖 ESLint、Prettier、Stylelint、Commitlint、Remarklint 与 semantic-release，可整体安装（@lobehub/lint）或按工具单独取用；支持 JavaScript、TypeScript、React、Next.js、Remix、Vite 与 Expo/React Native 等技术栈。通过 create-lobe-lint CLI 检测包管理器与框架后写入配置并安装依赖，也提供手动接线方式。面向使用 LobeHub 约定或希望复用同一套规范的 JS/TS 项目开发者。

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

- npx create-lobe-lint 一条命令完成配置写入与依赖安装，支持 --preset -y 非交互模式
- 提供 9 个包：ESLint/Prettier/Stylelint/Commitlint/Remarklint/semantic-release 配置及 Oxlint 规则集
- 适配 React、Next.js、Remix、Vite、Expo/React Native 多框架的 defineConfig 选项
- 声明 Agent-friendly：非交互式设置可由编码代理一步执行

## 适用场景

- 为新的 Next.js 或 Vite 项目快速接入统一的 lint 与格式化规范
- 通过 Gitmoji commit 检查与 semantic-release 自动化版本和变更日志
- 让编码代理按给定 prompt 自动完成项目 lint 配置并修复问题

## 场景标签

 · 领域:开发者工具/前端工程化

## 证据(README 行号)

> L5: Shared ESLint, Prettier, Stylelint, Commitlint, Remarklint and semantic-release configs from LobeHub, plus the `crea
> L38: - **Agent-friendly** - Non-interactive setup a coding agent can run in one step
> L48: It detects your package manager, TypeScript and React framework, asks which tools you want, writes the config files

## 星数曲线

```mermaid
xychart-beta
    title "lobehub/lobe-lint 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-12-03 45 → 2027-01-02 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4ac2f9f10b88` · [字段定义](../../DATASET.md)*
