# kerbelp/metatron

⭐ 27 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/kerbelp/metatron) · [官网](https://getmetatron.com/) · 个人维护

**给 AI 编码 agent 提供团队决策知识的 git 原生上下文层**

以 markdown 决策文件（OKF 格式，含 pattern/scope/rationale/confidence 字段）将团队实现决策版本化在 git 仓库中，供任意可读文件的编码 agent 在写代码前查阅；agent 提交的学习内容以候选形式存在，须经人工 PR 审查晋升。默认 files-first 模式无需服务器，另可自托管为 MCP server（SQLite 存储、相关性排序、反馈闭环）。提取步骤需 Anthropic API key，serve/ui/candidates 全本地运行。安装方式含 pip/uv/安装脚本/Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 决策以结构化 markdown 文件存于 git，PR 审查作为人工把关门槛，无自动晋升
- 默认 files-first 模式无需服务器；可选自托管 MCP server（SQLite、相关性排序）
- mirror 命令在文件与数据库间无损双向同步，OKF v0.1 格式可移植
- README 附 ACM 论文与 SWE-bench Verified 预注册研究及复现材料

## 适用场景

- 让编码 agent 在改代码前遵循团队已有约定与已否决方案
- 将新人/agent 需要了解的项目隐性约定沉淀为可审查文件
- 在私有代码库上自托管 agent 上下文知识库并做在线部署

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Metatron captures a codebase's real implementation decisions — preferred
> L34: For teams that want a serving layer on top, Metatron also runs as a self-hosted
> L102: **Files-first (default):** onboard with `context setup`, and the repo itself runs

## 星数曲线

```mermaid
xychart-beta
    title "kerbelp/metatron 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-27 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5e572d75d0db` · [字段定义](../../DATASET.md)*
