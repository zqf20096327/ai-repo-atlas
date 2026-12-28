# 0xclaw-ai/0xClaw

⭐ 17 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/0xclaw-ai/0xClaw) · [官网](https://0xclaw-ai.github.io) · 组织维护

**自主参赛的 hackathon agent：给 URL 即完成研究到提交**

0xClaw 是一个自主开放型 agent，输入 hackathon 链接后在本地机器上自主完成研究、创意、选题、规划、编码、测试与提交文档七个阶段的工作，并在聊天中继续迭代已完成项目。核心机制为阶段感知的预算分配（BudgetRouter）与时间压力引导（DeadlineFramer），两者为可独立安装的可选组件，基于 Qwen3.5-2B 的 LoRA 适配器做本地推理。默认安装不依赖这些组件及其模型依赖。配置通过 .env 完成，示例使用 Z.ai Coding Plan 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七阶段自主工作流：研究、创意、选题、规划、编码、测试、提交文档
- BudgetRouter 与 DeadlineFramer 可选组件提供阶段预算与截止时间引导
- 配套 LoRA 训练管线、Qwen3.5-2B 适配器与脱敏数据集（Hugging Face）
- 附论文（EMNLP 2026 Findings）、网站、演示视频与 BibTeX

## 适用场景

- 给 agent 一个 hackathon 链接，让它自主完成参赛项目
- 研究自主 agent 在时间压力下的预算分配行为
- 复用其训练管线与数据集做阶段路由相关研究

## 场景标签

`编码 Agent` `微调` · 领域:编码与开发

## 证据(README 行号)

> L28: **Give 0xClaw a hackathon URL — it researches, codes, tests, and prepares the submission on your machine.**
> L29: Its seven-phase workflow covers research, ideas, selection, planning, coding,
> L6:  Autonomous open-ended agents with phase-aware budget allocation and temporal pressure

## 星数曲线

```mermaid
xychart-beta
    title "0xclaw-ai/0xClaw 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `810fbdaa7116` · [字段定义](../../DATASET.md)*
