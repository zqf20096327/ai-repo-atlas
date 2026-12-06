# microsoft/upgrade-agent-plugins

⭐ 57 · PowerShell · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/microsoft/upgrade-agent-plugins) · 组织维护

**GitHub Copilot 升级插件：用 AI agent 升级应用语言/框架/运行时版本**

作为 GitHub Copilot 的插件发布，提供名为 Upgrade 的 AI agent：评估应用程序、生成升级计划、应用代码修改并通过交互式工作流验证结果，用于将应用升级到更新的语言、框架与运行时版本。可通过 GitHub Copilot 应用（插件市场安装）、Copilot CLI（plugin marketplace 命令）或 Copilot Coding Agent（经 pull request 直接执行升级）三种方式使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种使用入口：Copilot 应用插件、Copilot CLI、Copilot Coding Agent
- 升级工作流：评估应用→生成升级计划→应用代码改动→验证结果
- 支持 Copilot Cloud Agent 经 pull request 直接升级项目

## 适用场景

- 把现有项目升级到新版 .NET 等运行时
- 在 CLI 中让 agent 自动完成框架版本迁移
- 通过 pull request 流程批量升级仓库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: GitHub Copilot upgrade is an AI-powered agent that helps you upgrade applications to newer versions of languages, fr
> L7: GitHub Copilot upgrade is available from both the GitHub Copilot app and GitHub Copilot CLI.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/upgrade-agent-plugins 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-21", "2026-11-26", "2026-12-05", "2026-12-06"]
    y-axis "stars" 42 --> 58
    line [44, 43, 46, 49, 52, 54, 55, 57, 57]
```

2026-11-02 44 → 2026-12-06 57（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e4a5f17b8a4c` · [字段定义](../../DATASET.md)*
