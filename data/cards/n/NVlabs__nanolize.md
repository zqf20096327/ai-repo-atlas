# NVlabs/nanolize

⭐ 1,320 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护 · 中文 README

**用编码 Agent 将任意仓库重写为省 token 的 nano 版本**

nanolize 以插件/MCP 服务器形式接入用户已有的编码 Agent（Claude Code、Codex、Gemini CLI 等），由 Agent 对指定仓库执行重写，目标是减少 token 消耗并保留选定行为。运行过程在独立分支的 nanolize-runs 目录中进行，不触碰原 checkout；本地页面可选保留能力，支持 unattended 模式与 Slack 集群文档。附带 23 个已发布的 nano 仓库示例与 1,318 条冻结行为检查结果，需 Python 3.11+、Git 与已登录的编码 Agent。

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

- 以 Claude Code 插件或 MCP 服务器（nanolize serve）接入已有编码 Agent
- 重写工作全部在独立分支进行，不改动原 checkout 或分支
- 23 个示例仓库全部通过 1,318/1,318 冻结行为检查
- 提供 CLI 运行参数（scope/parallel/pair/carry 等）与中文手册

## 适用场景

- 降低编码 Agent 读取和编辑大型代码库的 token 开销
- 为目标仓库生成保留选定行为的精简版本
- 在 Slurm 集群等环境批量执行仓库重写

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: Agents write more of our code every day, and codebases bloat. Bloat is cognitive load. Agents pay for it in tokens,
> L46: 2. Add the plugin to your agent (or start the MCP server directly with `nanolize serve` in any other MCP client):

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/nanolize 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 121 --> 1429
    line [230, 716, 907, 978, 1022, 1115, 1320]
```

2026-12-09 230 → 2026-12-16 1,320（+1,090）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `9c5f2b6506c8` · [字段定义](../../DATASET.md)*
