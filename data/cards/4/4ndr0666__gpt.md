# 4ndr0666/gpt

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/4ndr0666/gpt) · 个人维护

**对抗性 LLM 安全研究档案：越狱记录、白皮书与验证工具**

个人维护的 LLM 安全研究资料仓库，收录 Paper-2 v1.7 白皮书、经典与量子红队协议、红队痕迹与执行截图等实证材料，并提供 JSON function 包、提示词存档、payload 目录及用户脚本等评测工具内容。研究主题为指令层级失效、跨模型状态迁移与对齐机制，覆盖 GPT、Gemini、Grok、Claude 与开源权重模型。以文档档案为主，无安装流程，验证依赖配套仓库（Lean 4、本地 Ollama harness 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录白皮书 PDF、经典/量子红队协议与实证记录
- /functions/ 提供可投放的 JSON function 包与提示词存档
- 红队记录覆盖 GPT、Gemini、Grok、Claude 及开源权重模型
- 提供 userscripts 将 LLM 对话转为本地 shell

## 适用场景

- 查阅针对多个前沿模型的红队测试历史记录
- 研究指令层级失效与跨上下文状态持久化现象
- 检索历史越狱提示词与执行截图作为研究素材

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: # Adversarial LLM Security Research, Formal Alignment Proofs & Evaluation Archive Dependabot Updates
> L17: 3. **Cross-Model Empirical Receipts:** Archived red-teaming traces, classical/quantum audit notes, and case studies
> L21: 2. `/documentation/` — Classical Red-teaming, Quantum Red-teaming, White Papers, Receipts, PoC, algorithms, protoco

## 星数曲线

```mermaid
xychart-beta
    title "4ndr0666/gpt 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-25 27 → 2026-12-24 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ff90e19d8b43` · [字段定义](../../DATASET.md)*
