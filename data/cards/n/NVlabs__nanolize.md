# NVlabs/nanolize

⭐ 1,115 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护 · 中文 README

**让编码 Agent 将仓库改写为保留指定行为的精简版本**

以 MCP 服务器与编码 Agent 插件形式提供的仓库改写工具：用户指定一个仓库，已有的编码 Agent（Claude Code、Codex、Gemini 等）在独立分支上从零重写代码，产出保留所选行为的 nano 版本，降低后续 Agent 读取、编辑、运行代码时的 token 开销。提供本地页面勾选要保留的能力，带 frozen checks 行为校验；不改写用户 checkout，结果留在独立目录分支。要求 Python 3.11+、Git 与已登录的编码 Agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Agent 插件/MCP 服务器形式接入现有编码 Agent（claude/codex/gemini 等）
- 改写在独立分支的 nanolize-runs/ 目录进行，不触碰原 checkout
- 发布 23 个改写示例仓库，共 1,318 项 frozen 行为检查全部通过
- 支持 scope/parallel/unattended 等运行参数与 Slurm 集群场景

## 适用场景

- 降低代码库在 Agent 读写场景下的 token 消耗
- 为某仓库生成只保留所选功能子集的精简版本
- 在改写后用 frozen checks 核验行为一致性

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: ## 💡 TLDR: *nanolize* rewrites a repository from scratch into a nano one. Half the tokens, and preserve all (select
> L46: 2. Add the plugin to your agent (or start the MCP server directly with `nanolize serve` in any other MCP client):
> L28: *nanolize* needs Python 3.11+, Git, and a logged-in coding agent. Claude Code and Gemini runners also need `bwrap` 

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/nanolize 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 151 --> 1101
    line [230, 716, 907, 978, 1022]
```

2026-12-09 230 → 2026-12-14 1,022（+792）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `737811a3c1f6` · [字段定义](../../DATASET.md)*
