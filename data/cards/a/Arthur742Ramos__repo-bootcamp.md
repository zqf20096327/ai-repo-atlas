# Arthur742Ramos/repo-bootcamp

⭐ 152 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Arthur742Ramos/repo-bootcamp) · 个人维护

**把 GitHub 仓库变成新人入职文档包的 CLI 开发者工具**

基于 GitHub Copilot SDK 与确定性静态分析器，将仓库转换为互相引用、带证据校验的 Day 1 入职资料包，60 秒内生成 12+ 个 Markdown 文档（架构、依赖图、安全、指标、入门任务等），并提供 --no-ai 离线模式、本地 MCP server、GitHub Action 与 Web 演示界面。支持多生态依赖提取（npm/Cargo/pip/Go/.NET/Java）、monorepo、私有及自托管 Git；AI 模式需 Copilot SDK 访问权限，模型从账户可用列表查询并可经 --model 覆盖。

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

- Copilot SDK 代理式探索仓库，逐条校验模型给出的路径并附源码摘录
- --no-ai 离线模式运行全部确定性分析器，无需 Copilot token
- 本地 stdio MCP server 暴露 repo_scan/repo_deps 等工具供编码代理调用
- 生成 AGENTS.md 与 copilot-instructions.md 编码代理上下文文件

## 适用场景

- 新成员入职前自动生成仓库阅读资料与入门任务
- CI 中把关入职就绪度并导出 SARIF 安全报告
- 为编码代理生成经证据校验的项目上下文文件

## 场景标签

 · 领域:开发者工具/文档生成

## 证据(README 行号)

> L29: **Repo Bootcamp** uses the GitHub Copilot SDK and deterministic static analyzers to turn a repository into an inter
> L40: _Generate comprehensive onboarding docs in under 60 seconds_

## 星数曲线

```mermaid
xychart-beta
    title "Arthur742Ramos/repo-bootcamp 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 137 --> 153
    line [138, 139, 140, 141, 144, 145, 147, 148, 149, 150, 151, 152, 152]
```

2026-11-18 138 → 2026-12-17 152（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bc1d98b46334` · [字段定义](../../DATASET.md)*
