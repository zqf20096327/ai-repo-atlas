# Arthur742Ramos/repo-bootcamp

⭐ 165 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Arthur742Ramos/repo-bootcamp) · 个人维护

**把任意 Git 仓库转成 Day 1 新人入职文档包的 CLI**

基于 Microsoft Copilot SDK 与确定性静态分析器，将 GitHub/GitLab/Bitbucket/Azure DevOps 或自托管 Git 仓库转换为互联且经证据核验的入职文档套件，60 秒内生成 12+ 个 markdown 文件。代理式探索对每个模型命名的路径与真实 checkout 核对，缺失路径被剔除并记录在 manifest 中。支持 --no-ai 离线确定性模式运行 12 种分析器；提供本地 MCP server 供编码代理查询依赖、影响面与任务；支持 monorepo、多语言依赖生态与私有仓库认证。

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

- 生成 BOOTCAMP.md、ARCHITECTURE.md、CODEMAP.md 等 12+ 个入职文档
- --no-ai 离线模式无需 Copilot token 即可运行全部独立分析器
- 本地 stdio MCP server 暴露 repo_scan/repo_deps 等工具给编码代理
- 支持 npm/Cargo/pip/Go/.NET/Java 多生态依赖提取与私有自托管 Git

## 适用场景

- 新成员加入团队时快速生成本地仓库的入门文档
- 为编码代理生成经证据核验的 AGENTS.md / copilot-instructions.md
- 在 CI 中以 SARIF 输出拦截入职就绪度并生成 PR 影响摘要
- 无网络/无 token 环境下离线分析代码库健康度与依赖图

## 场景标签

 · 领域:开发者工具/文档生成

## 证据(README 行号)

> L29: **Repo Bootcamp** uses the Microsoft Copilot SDK and deterministic static analyzers to turn a repository into an in
> L45: - **Offline deterministic mode (`--no-ai`)** — Generate full onboarding kits and run all standalone analyzers (`sca

## 星数曲线

```mermaid
xychart-beta
    title "Arthur742Ramos/repo-bootcamp 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 147 --> 164
    line [148, 149, 150, 151, 152, 154, 156, 157, 158, 159, 160, 161, 163, 163]
```

2026-12-04 148 → 2027-01-02 163（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `361a424d21d9` · [字段定义](../../DATASET.md)*
