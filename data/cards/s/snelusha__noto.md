# snelusha/noto

⭐ 60 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/snelusha/noto) · [官网](https://noto.snelusha.dev) · 个人维护

**开发者 CLI：根据暂存改动生成 commit message**

noto 是一个命令行工具，读取 git 暂存区的改动，调用 Gemini 生成上下文相关的 commit message，默认自动提交，也支持仅预览（--preview）、复制到剪贴板（--copy）以及在提交前交互式编辑。模型通过 Google Generative API key 配置（环境变量或内置 config 命令），可指定模型（--model / NOTO_MODEL / 配置文件）。支持通过 noto init 生成项目级 commit 规范文件，并可结合提交历史或风格描述生成。npm 全局安装，自带 upgrade 命令更新。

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

- 基于暂存改动生成 commit message 并默认自动提交
- 支持预览、复制、提交前交互式编辑
- noto init 可从提交历史或风格描述生成项目级 commit 规范
- 模型/API key 多级配置：flag > 环境变量 > 配置文件 > 默认

## 适用场景

- 不想手写 commit message 时按改动自动生成
- 团队需要统一 commit 格式（如 ticket 前缀）的项目
- 复用或修改上一次生成的 commit message（noto prev）

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: - **Instant Commit Messages**: Generate clear, context-aware messages based on staged changes.
> L27: Before using noto, you must configure your Google Generative API key. You can now provide your API key in two ways:

## 星数曲线

```mermaid
xychart-beta
    title "snelusha/noto 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 58 --> 61
    line [59, 60, 60]
```

2026-11-13 59 → 2026-12-12 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `272657ea32dd` · [字段定义](../../DATASET.md)*
