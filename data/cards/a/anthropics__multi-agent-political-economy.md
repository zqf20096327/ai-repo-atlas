# anthropics/multi-agent-political-economy

⭐ 91 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/anthropics/multi-agent-political-economy) · 组织维护

**五个多智能体政治经济学模拟实验的提示词与实验框架**

配套博客文章的研究工件，包含五个多智能体实验的运行框架与其中四个实验的 agent 提示词：公地悲剧、规则扩散、协调失败、搭便车、信息级联。通过 python -m harness 命令按实验名运行，支持指定模型 ID 与实验条件（如 no-intervention/main），实验曾在 Claude Haiku/Sonnet/Opus 上运行。README 声明不维护、不接受贡献；无花费上限，默认运行量从约千次到数十万次请求不等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个多智能体实验框架与提示词（公地悲剧/规则扩散/协调失败/搭便车/信息级联）
- 支持 --model 与 --condition 参数控制模型与实验条件
- 可用 stand-in:first-tool 以脚本化 agent 无 key 运行前四个实验
- 信息级联实验依赖外部 swarm-cascades 仓库指定 commit

## 适用场景

- 复现博客文章中的多智能体行为实验
- 以不同模型 ID 运行同名实验条件做对比
- 以脚本化 stand-in 模式在无 API key 下查看实验流程

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: This repository contains code for the five experiments in the accompanying blog post, and the agents' prompts for fo
> L16: * For the first four experiments, `python -m harness run EXPERIMENT --help` lists the conditions (`no-intervention`

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/multi-agent-political-economy 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 98
    line [13, 43, 52, 53, 54, 58, 60, 66, 68, 74, 75, 77, 78, 79, 82, 85, 90, 91, 91]
```

2026-12-10 13 → 2027-01-02 91（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `241557935a2c` · [字段定义](../../DATASET.md)*
