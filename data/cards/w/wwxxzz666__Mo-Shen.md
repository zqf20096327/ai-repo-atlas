# wwxxzz666/Mo-Shen

⭐ 16 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/wwxxzz666/Mo-Shen) · 个人维护 · 中文 README

**面向创作者的 7 智能体接力小说生成工作台**

把小说创作拆为策划→世界观→角色→大纲确认→写作→审校→总编的流水线，7 个专职 Agent 基于 AgentScope 2.x 协作、共享故事状态；v1 曾基于 LangGraph。提供 Web/H5 工作台、命令行与微信小程序三端；支持三档工作流模式、每章字数控制（300–5000）、试写风格继承、大纲确认关口、后台任务恢复与故事持久化。通过 .env 配置 API Key 使用云端模型，可自托管部署；Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个专职 Agent（Planner/Worldbuilder/Character/Outline/Writer/Reviewer/Showrunner）接力协作
- 三档工作流模式 quick/standard/deep，深度模式含连续性审校
- 200 字试写风格继承与大纲确认关口
- SSE 流式输出与后台任务暂停/恢复

## 适用场景

- 生成中短篇或连载小说初稿
- 通过深度模式保持长篇人设与伏笔一致性
- 自托管部署创作并导出作品
- 命令行一键生成草稿

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L22: > **墨神 v2.0.3** 把「写小说」拆成专业流水线：**策划 → 世界观 → 角色 → 大纲确认 → 写作 → 审校 → 总编**。
> L23: > 每个环节由专职 AI 智能体负责，共享同一份故事状态，接力推进到成稿——而不是把所有事丢给一个模型一次写完。
> L114:  - `roles.py`：Planner / Worldbuilder / Character / Outline / Writer / Reviewer / Showrunner

## 星数曲线

```mermaid
xychart-beta
    title "wwxxzz666/Mo-Shen 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b5607a101a40` · [字段定义](../../DATASET.md)*
