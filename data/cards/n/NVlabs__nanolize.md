# NVlabs/nanolize

⭐ 1,473 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护 · 中文 README

**给 coding agent 用的仓库瘦身技能/插件：改写 repo 为 nano 版**

NVIDIA Labs 出品的 agent 技能与 CLI 插件，含两部分：nano-skill 是常驻技能，使 agent 写代码时保持精简（覆盖通用软件与 Code2Video 场景，支持 GLSL/Three.js/Blender/C++）；nanolize CLI 将已有仓库改写为行为保持的紧凑版本，支持交互式能力选择、无人值守全仓改写、视频/音频校验的产品模式，并支持 Slurm GPU 集群参数。需 Python 3.11+、Git，Linux 上依赖 bubblewrap；运行产物存于独立目录，不触碰原 checkout。提供中文手册。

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

- nanolize 可将任意仓库改写为 nano 仓库，冻结行为检查通过（1,318/1,318）
- nano-skill 通过渐进式披露按需加载技能与 references
- Code2Video 产品模式：追踪渲染读取的文件并校验视频/音频
- 支持 Claude Code/Codex/Gemini/Cursor 等多种 harness 与 MCP

## 适用场景

- 把已有代码仓库改写成 token 消耗更少的紧凑版本
- 让 coding agent 从一开始就写精简代码
- 对生成程序化视频的仓库做渲染校验后瘦身

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: Write nano code from the start, or rewrite any repo into a nano one.
> L22: - ***nano-skill*** is an always-on skill that keeps agent-written code lean from the first pass—across **general so
> L23: - ***nanolize*** rewrites any existing repository into a compact nano repo while preserving every behavior you sele

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/nanolize 星数(近 10 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 106 --> 1597
    line [230, 716, 907, 978, 1022, 1115, 1320, 1366, 1446, 1473]
```

2026-12-09 230 → 2026-12-19 1,473（+1,243）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `61f367076926` · [字段定义](../../DATASET.md)*
