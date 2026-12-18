# NVlabs/nanolize

⭐ 1,446 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护 · 中文 README

**把任意代码库改写为行为保留的 nano 精简版**

nanolize 是一个由编码 agent 驱动的代码库精简工具：安装后指定一个仓库，由用户已在使用的编码 agent（Claude Code、Codex、Gemini 等）执行改写，目标是在保留既有行为检查通过的前提下降低读取/编辑/运行代码的 token 开销。改写通过 agent 插件或 MCP 服务器（nanolize serve）接入，本地页面可选择保留的能力，支持 scope/unattended 等运行参数。所有改动落在 nanolize-runs/ 下的独立分支，不触碰原 checkout；Python 3.11+ 与 Git 为必要条件。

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

- 以 agent 插件或 MCP 服务器（nanolize serve）形式接入已有编码 agent
- 改写仅发生在 nanolize-runs/ 独立分支，不触碰原 checkout
- 23 个示例重写仓库附 1,318/1,318 冻结行为检查结果
- 支持 scope/parallel/pair/carry/untested/performance 等运行选项及 Slurm 集群

## 适用场景

- 为 agent 高频读写的仓库降低 token 消耗
- 在保留行为检查的约束下精简开源依赖库
- 在 Slurm 集群上批量执行仓库重写任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: ## 💡 Rewrite any repo into a nano one, and keep every behavior you want.
> L48: 2. Add the plugin to your agent (or start the MCP server directly with `nanolize serve` in any other MCP client):
> L30: *nanolize* needs Python 3.11+, Git, and a logged-in coding agent. Claude Code and Gemini runners also need `bwrap` 

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/nanolize 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 109 --> 1567
    line [230, 716, 907, 978, 1022, 1115, 1320, 1366, 1446]
```

2026-12-09 230 → 2026-12-18 1,446（+1,216）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `36cb4c71bc67` · [字段定义](../../DATASET.md)*
