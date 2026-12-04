# expectedparrot/edsl

⭐ 524 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/expectedparrot/edsl) · [官网](https://docs.expectedparrot.com) · 组织维护

**用 AI 代理和 LLM 设计、运行并分析调查与实验的 Python 库**

MIT 许可的 Python 库，用于设计与运行 AI 驱动的问卷调查和社会科学/市场研究模拟：用户以自然语言描述研究，由编码代理（Codex、Claude Code、Cursor 等）调用 EDSL 编写并执行。支持问题分支、多 LLM 人格模拟作答、真实人类回收（链接/邮件/Prolific）、数据标注与一致性校验，结果可 SQL 查询、导出 CSV；提供响应缓存与作业共享以复现研究。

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

- 通过一个 Expected Parrot API key 接入 OpenAI、Anthropic、Google 等多个模型的托管推理
- 支持问卷逻辑：跳转、引用前题答案、矩阵/预算分配等多种题型
- 同一研究可同时投递给 AI 人格与真实人类受访者并对比结果
- 缓存模型响应、作业可保存与分享以复现

## 适用场景

- 用大量 LLM 模拟受访者做社会科学或市场研究
- 将 AI 标注与人工标注结果按记录 ID 对齐并检查分歧
- 投发问卷给真实受访者并回收结构化答案
- 设计交叉实验比较措辞、人格与模型对评分的影响

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Expected Parrot’s EDSL is an MIT-licensed Python library for surveys and simulations. You describe a study in natura
> L163: ## Run with LLM-Simulated Personas
> L181: |Compare AI models|Ask hundreds of models the same questions with one Expected Parrot key, use your own provider k

## 星数曲线

```mermaid
xychart-beta
    title "expectedparrot/edsl 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-27", "2026-12-04"]
    y-axis "stars" 507 --> 525
    line [510, 511, 508, 515, 518, 519, 521, 522, 521, 522, 523, 524]
```

2026-11-01 510 → 2026-12-04 524（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5d2e89b4b65f` · [字段定义](../../DATASET.md)*
