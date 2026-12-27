# Stunspot/TestForge

⭐ 17 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Stunspot/TestForge) · [官网](https://stunspot.github.io/TestForge/) · 个人维护

**给编码 Agent 提供风险驱动软件验证与行为评测纪律的工具集**

TestForge 打包两个 Agent 技能：$software-verification 重构影响面、按风险排序设计测试并出具可追溯的发布判定；$verification-reviewer 独立质疑证据链。仓库另含隔离的行为评测测试床，支持答案隔离、硬门槛、评审后基线封存与回归检测，可在 Codex 或本地 Ollama 模型上运行。面向使用编码 Agent 的开发者。安装方式为 Codex 插件市场或直接下载技能目录挂载到宿主。许可为拆分式：Python 代码用 MIT，Augment 文档用 CC BY-ND 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个自包含技能：软件验证与独立质疑复核，输出 READY/NOT_READY 等状态词汇
- 行为评测测试床：隔离运行、答案密钥不进被评模型、硬门槛与评审后基线晋升
- 提供 Codex 插件与 Claude/本地 shell 等多种宿主适配说明
- 确定性工具仅需 Python 3.10+，无强制第三方依赖

## 适用场景

- 给冻结的发布候选做一次风险驱动的验证判定
- 为自建的 Agent 能力运行隔离行为评测并跟踪回归
- 用独立复核技能挑战已有验证包的结论是否被证据支撑

## 场景标签

`模型评测` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: TestForge is a free Collaborative Dynamics Augment that gives coding Agents a verification discipline they do not re
> L28: This repository also includes the CD Augment evaluation testbed used to run isolated behavioral cases, keep answer 
> L38: - Run and track behavioral evals for other Augments with Codex or local Ollama models.

## 星数曲线

```mermaid
xychart-beta
    title "Stunspot/TestForge 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bd73aac3a4f7` · [字段定义](../../DATASET.md)*
