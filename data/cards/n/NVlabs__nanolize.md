# NVlabs/nanolize

⭐ 4,481 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护

**面向编码 agent 的技能与仓库精简工具及代码生成影片流程**

NVIDIA Labs 出品，含三部分：nano-skill 通用编码技能（指导 agent 写精简代码）、nano-code2video（多 agent 协调的流程，在 Slurm 集群上构建 Blender 场景并渲染影片）、nanolize（CLI 与插件，将已有仓库改写为精简版本，并在隔离 worktree 中运行行为校验）。支持 Claude Code、Codex、Gemini/Antigravity、Cursor 等 harness 的技能目录或插件安装，提供 MCP server。代码2视频完整流程需要一个四 GPU CUDA 节点与付费模型会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- nanolize 将现有仓库改写为精简版本并冻结行为校验（1,318/1,318 通过）
- nano-code2video harness 协调多 agent 在 Slurm 集群构建 Blender 场景并渲染影片
- 支持 Claude Code/Codex/Gemini/Cursor 的 skills 目录与插件安装
- 提供 MCP server 与 nanolize doctor 预检命令

## 适用场景

- 让编码 agent 从第一遍就写更省 token 的代码
- 用文字简报生成程序化 3D 影片
- 把已有仓库改写为更小的等价版本并保留行为

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L29:  src="docs/assets/readme/repository-tree.svg" width="100%" align="top" alt="Repository tree. In nano-code2video/, h
> L112: - ***nano-skill*** helps agents write lean code from the first pass with the general-purpose nano-coding skill.
> L181: uv tool install --python 3.12 git+https://github.com/NVlabs/nanolize.git

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/nanolize 星数(近 20 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 4906
    line [230, 716, 907, 978, 1022, 1115, 1320, 1366, 1446, 1473, 1502, 1545, 1578, 1782, 2060, 2441, 2980, 3529, 4014, 4481]
```

2026-12-09 230 → 2026-12-30 4,481（+4,251）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `cf36f33cdad9` · [字段定义](../../DATASET.md)*
