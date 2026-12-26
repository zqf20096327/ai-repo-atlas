# airscripts/agentskill

⭐ 42 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/airscripts/agentskill) · [官网](https://github.com/airscripts/agentskill/releases) · 个人维护

**把代码库提取为结构化证据，供 AI agent 生成 AGENTS.md**

Rust 编写的命令行工具与 LLM 技能包的组合：CLI 以只读、确定性方式遍历仓库，运行 7 个独立分析器（目录结构、代码风格度量、格式化/linter 配置、Git 历史、依赖图、符号命名、测试框架），输出结构化 JSON 证据；LLM 技能读取该证据撰写仓库专属的 AGENTS.md，并提供 init/enrich/update/audit 等工作流与 validate/drift 校验。分析器覆盖 60 个语言家族。Linux/macOS 提供安装脚本，Windows 提供 PowerShell 安装脚本，或经 Cargo 从源码安装；Linux 需 glibc 2.28+。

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

- 7 个并行运行的 Rust 分析器输出稳定 JSON 证据
- CLI 确定性只读，语义生成由 LLM 技能完成
- 覆盖 60 个目标语言家族及辅助格式检测
- 生成 AGENTS.md 与 AGENTS.reference.md 双层文档并支持漂移检查

## 适用场景

- 为新仓库生成 AI 编码 agent 可遵循的 AGENTS.md 约定文档
- 在仓库约定变更后用 drift 检查文档是否过期
- 多语言或 monorepo 项目提取编码规范证据

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L6: Turn any codebase into an `AGENTS.md` playbook AI coding agents can actually
> L119: agentskill is not a linter or a generic style-guide generator. It is a
> L129: Seven analyzers run independently and their results are combined in a stable

## 星数曲线

```mermaid
xychart-beta
    title "airscripts/agentskill 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-11-27 41 → 2026-12-26 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1a9a13dfa01c` · [字段定义](../../DATASET.md)*
