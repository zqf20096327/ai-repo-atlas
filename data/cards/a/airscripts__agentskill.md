# airscripts/agentskill

⭐ 42 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/airscripts/agentskill) · [官网](https://github.com/airscripts/agentskill/releases) · 个人维护

**把代码库提炼为 AI 编码代理可遵循的 AGENTS.md 的 CLI**

Rust 编写的 CLI 工具，由七个并行分析器（目录结构、代码风格度量、配置、Git 历史、导入图、符号、测试）读取仓库并输出规范化 JSON 证据，供配套的 LLM skill 据此撰写仓库专属的 AGENTS.md 指南；CLI 本身保持只读与确定性，语义内容由 LLM 生成。提供 validate 与 drift 命令对生成文档做严格校验与新鲜度检查，支持 60 个语言家族，Linux/macOS 有 shell 安装脚本，Windows 有 PowerShell 安装脚本，无 musl 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个独立分析器（scan/measure/config/git/graph/symbols/tests）输出稳定 JSON 证据
- 语义 Markdown 由 LLM skill 生成，CLI 保持确定性只读
- validate 与 drift 命令对 AGENTS.md 做严格校验与漂移检查
- 分析器矩阵覆盖 60 个语言家族

## 适用场景

- 为新代码库生成供编码代理遵循的 AGENTS.md
- 在仓库演进后用 drift 检查代理文档是否过时
- 为 monorepo 或多语言仓库提取代码规范证据

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L119: agentskill is not a linter or a generic style-guide generator. It is a
> L122: imports, symbols, and tests. It then emits structured evidence for an LLM.
> L129: Seven analyzers run independently and their results are combined in a stable
> L144: The seven analyzers are implemented in Rust and run in parallel where the

## 星数曲线

```mermaid
xychart-beta
    title "airscripts/agentskill 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-04 41 → 2027-01-02 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `9118eaf768cd` · [字段定义](../../DATASET.md)*
