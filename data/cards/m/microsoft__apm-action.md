# microsoft/apm-action

⭐ 24 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/microsoft/apm-action) · 组织维护

**为 CI 工作流安装 APM 并部署 agent 原语的 GitHub Action**

一行引用即可在 GitHub Actions 中安装 APM（Agent Package Manager）CLI 并执行 `apm install`，将 instructions、prompts、skills、agents 等 agent 原语部署到 CI 环境。提供多种模式：按 apm-version 固定 CLI 版本保证可复现、隔离模式内联依赖、setup-only 仅装 CLI、update 刷新分支/标签引用、pack 打包 bundle、release 一键发布（含 sha256 sidecar 与 marketplace.json 漂移检测）、restore 经 lockfile 校验的解包，并自动拦截含隐藏 Unicode 威胁的包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行 `uses: microsoft/apm-action@v1` 安装 APM 并执行 apm install，零配置
- 经 apm.lock.yaml 固定依赖 commit，按 action ref 固定 CLI 版本保证可复现
- 安装时自动阻断含关键隐藏字符发现的包，可生成 SARIF 审计报告
- 支持 pack/restore/multi-bundle restore 与跨 CI（GitLab/Jenkins/ADO 等价文档）

## 适用场景

- 在 CI 中为项目部署和管理 AI agent 配置资产
- 打包并发布 agent 原语 bundle 到 Claude Code marketplace
- 定时工作流刷新依赖引用并通过 PR 合入更新

## 场景标签

 · 领域:开发工具/CI-CD

## 证据(README 行号)

> L3: A GitHub Action that installs APM (Agent Package Manager) and deploys agent primitives (instructions, prompts, skill
> L13: This installs the APM CLI, reads your `apm.yml`, and runs `apm install`.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm-action 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-21", "2026-12-26"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-27 22 → 2026-12-26 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d2fafd30c0b2` · [字段定义](../../DATASET.md)*
