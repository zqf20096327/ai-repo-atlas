# doganarif/giq

⭐ 15 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/doganarif/giq) · 个人维护

**开发者的 Git 命令行包装器：AI 生成提交信息与状态洞察**

giq 是标准 Git 的命令行包装器：对暂存变更自动生成上下文相关的 commit message 候选、对工作区状态给出 AI 分析，未识别的命令原样透传给系统 Git，保持与标准 Git 命令兼容。需配置 OpenAI 或 Azure OpenAI 凭据方可使用 AI 功能；提供交互式 setup 向导，配置存于 ~/.config/giq/config.yaml，也可用环境变量覆盖。以 Go 编写，可通过 Homebrew、预编译二进制或源码构建安装，支持 macOS/Linux 多架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于暂存变更自动生成 commit message 建议
- AI 增强的工作区状态分析
- 未知 Git 命令透传，与标准 Git 兼容
- 交互式配置向导与环境变量配置

## 适用场景

- 提交代码时从 AI 生成的候选信息中选择 commit message
- 用自然分析快速理解当前工作区改动
- 作为日常 Git 的替代命令行入口使用

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: giq is a Git wrapper that enhances your Git workflow with AI-powered features. It provides intelligent commit messag
> L13: - **AI-Powered Commit Messages**: Automatically generates contextual commit messages based on your staged changes
> L15: - **Multi-Provider Support**: Works with both OpenAI and Azure OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "doganarif/giq 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-30 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e43676bfea18` · [字段定义](../../DATASET.md)*
