# weitse-hsu/MDArena

⭐ 17 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/weitse-hsu/MDArena) · [官网](https://github.com/weitse-hsu/MDArena) · 组织维护

**评估 AI agent 分子动力学工作流的开放基准（50 任务）**

MDArena 是一个用于评测 AI agent 在分子动力学（MD）工作流上表现的开放基准，包含源自真实计算化学研究项目的 50 个多步任务。每个任务捆绑输入文件、书面说明与自动验证器，任务在 Docker 容器中通过 Harbor CLI 运行并产出 pass/fail 或部分得分。覆盖蛋白质、膜、配体等体系与经典 MD、伞形采样、自由能计算等协议，支持 GROMACS、AMBER、OpenMM、PLUMED 等工具。仓库提供防作弊的网络阻断脚本与提交核验脚本，并嵌入禁止训练使用的 canary 标记。配套 arXiv 预印本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 个源自真实计算化学项目的多步 MD 任务，附自动验证器评分
- 任务在 Docker 容器中经 Harbor CLI 驱动，支持批处理配置
- 提供 GitHub 访问阻断与轨迹扫描脚本以防止查答案
- 嵌入 canary GUID 标记，请求排除出 LLM 训练语料

## 适用场景

- 评测不同 coding agent 完成分子动力学工作流的能力
- 贡献自己研究中的 MD 问题作为新任务
- 报告前核验 agent 运行轨迹是否访问了任务答案

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **MDArena** is an open benchmark for evaluating AI agents on molecular dynamics
> L21: Each task bundles the following: input files (e.g. a protein structure or trajectory), written instructions describ

## 星数曲线

```mermaid
xychart-beta
    title "weitse-hsu/MDArena 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-23", "2026-12-28"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-29 16 → 2026-12-28 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `5391650e4e5c` · [字段定义](../../DATASET.md)*
