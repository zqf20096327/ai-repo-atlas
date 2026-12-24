# NVlabs/nanolize

⭐ 2,060 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护 · 中文 README

**把仓库重写为紧凑 nano 版本的 agent 技能与 CLI 插件**

面向使用编码 agent 的开发者：nano-skill 是安装到 agent skills 目录的常驻技能，让 agent 首轮即写出精简代码，覆盖通用软件与 Code2Video（GLSL/Three.js/Blender/C++）；nanolize CLI/插件把已有仓库重写为保留所选行为的紧凑 nano 仓库，支持交互式能力选择、无人值守全量重写、视频/音频校验模式、Slurm GPU 集群运行，运行产物隔离在 nanolize-runs 目录不触碰原检出。README 给出多语言基准的 token 缩减数据与 1318 项行为冻结检查结果。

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

- nano-skill 零守护技能文件夹，按需渐进加载（通用软件与 Code2Video 两套）
- nanolize CLI/插件将现有仓库重写为保留行为的 nano 仓库，支持交互选择与无人值守模式
- product=video 模式：追踪渲染读取文件，校验视频与音频后原地缩减代码
- 支持 Claude Code、Codex、Gemini/Antigravity、Cursor 等多个 harness 及 Slurm 集群、--cn 选项

## 适用场景

- 让编码 agent 从第一轮就写出更省 token 的精简代码
- 把已有仓库重写为保留功能的紧凑版本以降低上下文消耗
- 对程序化视频仓库做带渲染校验的代码缩减
- 在 Slurm GPU 集群上批量运行重写任务

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L22: - ***nano-skill*** is an always-on skill that keeps agent-written code lean from the first pass—across **general so
> L23: - ***nanolize*** rewrites any existing repository into a compact nano repo while preserving every behavior you sele
> L90: > **Requirements:** Python 3.11+, Git, and `bwrap` (bubblewrap) on Linux (required for Claude Code / Gemini runners

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/nanolize 星数(近 15 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 47 --> 2243
    line [230, 716, 907, 978, 1022, 1115, 1320, 1366, 1446, 1473, 1502, 1545, 1578, 1782, 2060]
```

2026-12-09 230 → 2026-12-24 2,060（+1,830）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `88cbec7325e3` · [字段定义](../../DATASET.md)*
