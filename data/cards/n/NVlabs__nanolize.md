# NVlabs/nanolize

⭐ 2,060 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护 · 中文 README

**让编码 Agent 写精简代码并压缩现有仓库的技能/插件**

NVIDIA Labs 发布的面向编码 Agent 的工具，含两部分：nano-skill 是常驻技能文件夹（nano-coding 面向通用软件，nano-code2video 面向 GLSL/Three.js/Blender/C++ 等程序化视频），安装到各 Agent 的 skills 目录后按需加载；nanolize 是 CLI 与 Claude/Codex 插件，把现有仓库重写为保留所选行为的紧凑版本，并通过冻结行为检查验证。要求 Python 3.11+、Git，Linux 上需要 bubblewrap。README 报告 9 个 Python 全仓库基准平均减少 45.3% token，1,318 项行为检查全部通过。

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

- nano-skill 技能文件夹可装入 Claude/Codex/Gemini/Cursor 等多种 Agent 的 skills 目录
- nanolize CLI/插件将现有仓库重写为保留行为的紧凑版本
- product=video 模式追踪渲染读取文件并校验输出视频与音频
- 支持 Slurm 集群标志（gpu_partition/gpu_qos）与 --cn 选项

## 适用场景

- 让编码 Agent 从第一遍就写出精简代码
- 把已有仓库压缩为 token 更少的 nano 版本
- 对程序化视频仓库做渲染校验后压缩
- 在 Slurm GPU 集群上批量执行重写任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: - ***nano-skill*** is an always-on skill that keeps agent-written code lean from the first pass—across **general so
> L23: - ***nanolize*** rewrites any existing repository into a compact nano repo while preserving every behavior you sele
> L42: Copy the zero-daemon skill folders from `nano-skill/`—**`nano-coding`** (general software) and **`nano-code2video`*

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5f9cdc8fa6c4` · [字段定义](../../DATASET.md)*
