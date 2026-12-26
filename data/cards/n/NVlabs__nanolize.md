# NVlabs/nanolize

⭐ 2,980 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护

**让编码 Agent 以更少 token 写代码的技能与仓库简化工具**

NVIDIA Labs 出品的工具集，含三个部分：nano-skill 提供通用编码规则让 Agent 首次输出即写精简代码；nanolize 将已有仓库重写为精简版本，在隔离 worktree 中运行并用冻结行为检查验证保留的行为；nano-code2video harness 在 Linux Slurm 集群上协调多个 Agent 构建 Blender 场景并渲染影片，也支持单 Agent 技能模式。安装为 uv tool CLI 与 Claude/Codex 插件形式，完整渲染示例需 4 张 CUDA GPU 与付费模型会话，可先用 CPU 冒烟测试。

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

- nanolize CLI 将任意仓库重写为精简版并以冻结行为检查验证（23 个仓库 1,318/1,318 检查通过）
- nano-code2video harness 在 Slurm 集群协调多 Agent 构建 Blender 场景、渲染影片
- 技能文件直接复制到 Claude Code/Codex/Gemini/Cursor 的 skills 目录，无需守护进程
- 以 Claude 插件（/nanolize 命令）与 Codex 插件两种方式接入 Agent

## 适用场景

- 让我的编码 Agent 从一开始就写更省 token 的代码
- 把现有仓库安全地重写成更小的等价版本
- 用一段文字简介驱动多个 Agent 生成程序化 3D 影片

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L112: - ***nano-skill*** helps agents write lean code from the first pass with the general-purpose nano-coding skill.
> L119: The Nano Code2Video harness coordinates agents on a Linux Slurm cluster to build, review and render Blender scenes
> L176: You need **Python 3.11+ and Git**. On Linux, Claude Code and Antigravity runners use bubblewrap (`bwrap`) by defau

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/nanolize 星数(近 17 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 3255
    line [230, 716, 907, 978, 1022, 1115, 1320, 1366, 1446, 1473, 1502, 1545, 1578, 1782, 2060, 2441, 2980]
```

2026-12-09 230 → 2026-12-26 2,980（+2,750）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6a302465bd68` · [字段定义](../../DATASET.md)*
