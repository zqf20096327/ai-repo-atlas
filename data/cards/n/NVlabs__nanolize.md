# NVlabs/nanolize

⭐ 3,529 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护

**为编码 agent 精简代码库并生成 Blender 短片的工具集**

NVIDIA Labs 出品的编码 agent 配套工具集，含三部分：nano-skill 通用精简编码技能、nano-code2video 多 agent 协同 harness（在 Slurm 集群上构建 Blender 场景、比对镜头、渲染影片）、nanolize CLI/插件（将现有仓库重写为精简版本并在隔离 worktree 中校验行为，带 MCP server）。支持 Claude Code、Codex、Gemini/Antigravity、Cursor 等 agent 环境，安装为技能目录文件或 uv tool/插件；完整影片流程需 Slurm 集群、Blender 4.5、FFmpeg、bubblewrap 与付费模型会话。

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

- nanolize CLI 重写仓库并冻结行为校验（自报 1,318/1,318 项检查通过）
- nano-code2video harness 在 Slurm 集群协调多 agent 渲染 Blender 影片
- 以 SKILL.md 技能文件安装到 Claude Code/Codex/Cursor 等多种 agent 目录
- 提供 CPU 冒烟测试，可在不消耗模型额度下验证流水线

## 适用场景

- 我想把现有仓库重写得更精简同时保留行为
- 我想用多个 agent 协同渲染一段 Blender 程序化短片
- 我想给我的 agent 安装一套精简编码规则技能

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L112: - ***nano-skill*** helps agents write lean code from the first pass with the general-purpose nano-coding skill.
> L113: - ***nanolize*** simplifies an existing repository and verifies the behaviors you choose to preserve.
> L156: Choose **nano-coding** for general software, **nano-code2video** for procedural video, or both. From the repositor
> L176: You need **Python 3.11+ and Git**. On Linux, Claude Code and Antigravity runners use bubblewrap (`bwrap`) by defau

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/nanolize 星数(近 18 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 3858
    line [230, 716, 907, 978, 1022, 1115, 1320, 1366, 1446, 1473, 1502, 1545, 1578, 1782, 2060, 2441, 2980, 3529]
```

2026-12-09 230 → 2026-12-27 3,529（+3,299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `218800aec4c7` · [字段定义](../../DATASET.md)*
