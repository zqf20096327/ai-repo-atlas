# aloproducao2/webuild

⭐ 3 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/aloproducao2/webuild) · 个人维护

**给非开发者的 AI 建应用工作台：测试门禁决定合入**

webuild 是一个 Rust 编写的桌面工作室与 CLI，用户用自然语言描述应用，由可配置的 AI 引擎（DeepSeek、OpenRouter、Claude、CLI agent）生成带测试的代码；合入前必须通过 TDD 门禁（测试通过、spec ID 全覆盖、red-proof 验证新测试在旧代码上失败）。通过 GitHub Actions 将同一门禁作为 required status check，PR 即提案并支持 auto-merge。本地优先，项目为普通 git 仓库，API key 不离开本机。提供 Windows 安装包，桌面端依赖 WebView2，源码构建需 Rust 1.75+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三重 TDD 门禁：测试通过、spec 覆盖、red-proof 拒绝占位测试
- 多 AI 引擎接入：DeepSeek、OpenRouter、Claude API 与 Claude Code 等 CLI agent
- 9 个专家角色的 agent 团队与 SKILL.md 技能包
- GitHub 原生协作：publish、required gate 检查、只读权限 CI 与 auto-merge

## 适用场景

- 非开发者用自然语言描述并构建一个应用
- 团队要求 AI 生成的代码必须先写测试并通过门禁才能合入
- 在 GitHub 上用 required check 强制 AI 代码质量

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: **webuild is an AI-native app studio with a TDD gate.** You describe the problem; any AI engine
> L5:  Describe the app. Any AI builds it. Tests decide what ships.

## 星数曲线

```mermaid
xychart-beta
    title "aloproducao2/webuild 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `dc377a782d2e` · [字段定义](../../DATASET.md)*
