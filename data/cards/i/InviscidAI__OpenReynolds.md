# InviscidAI/OpenReynolds

⭐ 232 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/InviscidAI/OpenReynolds) · [官网](https://tryreynolds.com) · 组织维护

**让无CFD背景者用自然语言描述流体/传热问题并获得求解结果**

开源 CFD agent：用户用自然语言描述气流、冷却、加热或水流问题，agent 选择求解器、写算例、划分网格、运行 OpenFOAM 并监控残差，返回数值、图表与完整算例目录。结果经双重校验：`--review` 调两个独立模型分别核查数值与物理；`verify` 用代码做网格无关性等检查，可作 CI 门禁。求解器对照 88 个已发表实验验证。可本地（Docker/自有 OpenFOAM/内置求解器）、托管或 Isaac Sim 内运行，并提供 MCP server、Python SDK 与 GitHub Action。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言输入，自动选求解器、写算例、划网格、运行并返回结果文件
- 双重结果校验：独立模型评审 + 无模型的代码级 verify 检查（可作 CI 门禁）
- 求解器对照 88 个已发表实验（86 篇论文）验证，结果公开列出
- 支持 MCP 客户端调用、Python SDK、GitHub Action 与 Isaac Sim 实时 GPU 流体

## 适用场景

- 评估散热方案：风扇布局或散热片能否压住芯片温度
- 计算 STL 模型在不同速度下的升力与阻力
- 风工程：行人高度风环境或管道压力降评估
- 机器人训练中接入实时流体仿真（下洗、溢水）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Cool a PC, heat a house, size a radiator, fly a drone. Describe it in plain English; an open-source
> L36: It picks the solver, writes the case,
> L155: Any model that can see: Reynolds' own, Anthropic, OpenAI, or a local one through Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "InviscidAI/OpenReynolds 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 118 --> 242
    line [128, 184, 194, 198, 204, 212, 215, 218, 220, 222, 224, 225, 226, 227, 229, 231, 232, 232]
```

2026-12-03 128 → 2027-01-01 232（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d9c9821f91cb` · [字段定义](../../DATASET.md)*
