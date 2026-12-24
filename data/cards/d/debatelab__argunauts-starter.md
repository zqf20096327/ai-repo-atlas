# debatelab/argunauts-starter

⭐ 5 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/debatelab/argunauts-starter) · 组织维护

**用 AI agents 分析文本论证结构的多智能体项目模板**

基于 argunauts-starter 模板创建仓库后，用户将 Markdown 源文本放入 corpus/ 目录，由 8 个分工明确的 AI agents（project-manager/annotator/mapper/reconstructor/review-lead 等）协作产出三类结果：文本注释、Argdown 格式论证地图、以及形式化后用 Z3 验证有效性的前提-结论重构，三者相互交叉链接。运行环境支持 GitHub Codespaces/Devcontainer/Devbox 三种方式，通过 opencode 驱动 agents 执行，支持断点续跑和无人值守的 ralph 循环。默认通过 OpenRouter 调用 LLM，可在 models.yaml 中更换 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 分工协作：计划、注释、绘图、重构、审查、治理各自独立
- 论证重构经 Z3 形式化验证有效性
- 产出 Argdown 格式论证地图并与原文交叉链接
- 支持断点续跑与无人值守循环（最多 20 个 session）

## 适用场景

- 对论辩文本（如社论交锋）做系统的论证结构分析
- 生成论证地图用于批判性思维教学
- 将论证形式化为前提-结论结构并验证有效性

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L10: A team of AI agents that analyses the argumentation in your texts. You put source texts in `corpus/`; the agents pr
> L16: All three are cross-linked with each other and with the text. The method is *comprehensive argumentation analysis* 

## 星数曲线

```mermaid
xychart-beta
    title "debatelab/argunauts-starter 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-02 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `fef6bce876f8` · [字段定义](../../DATASET.md)*
