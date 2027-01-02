# NVlabs/nanolize

⭐ 4,733 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护

**让编码 agent 写精简代码并把文字简介生成影片的工具集**

面向编码 agent 的三个组成部分：nano-skill 提供通用精简编码规则，nanolize 将既有仓库重写为精简版本并在隔离 worktree 中验证保留行为（含 product=video 模式校验视频与音频）；nano-code2video harness 在 Slurm 集群上协调多个 agent 构建 Blender 场景并渲染影片。支持 Claude Code、Codex、Gemini/Antigravity、Cursor 的技能目录或插件安装。运行完整影片流程需要一个四 CUDA GPU 节点和付费模型会话，可先用 CPU 冒烟测试。README 披露成本数字为历史费率估算，且人工编辑参与成片。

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

- nano-skill 以 SKILL.md 形式装入多个 agent 框架的 skills 目录
- nanolize CLI 在隔离 worktree 中重写仓库并通过冻结行为检查验证
- Code2Video harness 在 Slurm 集群协调多 agent 渲染 Blender 影片
- 提供 MCP server 与 Claude/Codex 插件安装方式

## 适用场景

- 让 agent 从第一遍就写出更精简的代码
- 把已有仓库重写为 token 占用更少的版本并校验行为不变
- 用 agent 集群从文字简介生成 Blender 渲染短片

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29:  src="docs/assets/readme/repository-tree.svg" width="100%" align="top" alt="Repository tree. In nano-code2video/, h
> L157: - ***nano-skill*** helps agents write lean code from the first pass with the general-purpose nano-coding skill.
> L221: You need **Python 3.11+ and Git**. On Linux, Claude Code and Antigravity runners use bubblewrap (`bwrap`) by defau

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/nanolize 星数(近 23 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 5183
    line [230, 716, 907, 978, 1022, 1115, 1320, 1366, 1446, 1473, 1502, 1545, 1578, 1782, 2060, 2441, 2980, 3529, 4014, 4481, 4628, 4733, 4733]
```

2026-12-09 230 → 2027-01-02 4,733（+4,503）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `2dd961b3dcfe` · [字段定义](../../DATASET.md)*
