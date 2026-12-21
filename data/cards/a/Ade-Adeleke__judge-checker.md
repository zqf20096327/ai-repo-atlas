# Ade-Adeleke/judge-checker

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**校验 LLM judge 评分可信度并修正通过率的评测工具**

以 Python 库与 CLI 形式提供的 judge 校验工具：将 LLM 评审的 verdicts 与人工标注对齐，计算加权 kappa、Krippendorff's alpha、一致率置信区间，并按敏感度/特异度修正测试集通过率；支持 binary/ordinal/nominal/pairwise 四种标度与多标注者共识比较，可经 YAML 描述任意 LiteLLM 模型 judge 并检测跨次运行的一致性（flip rate、Fleiss kappa）。每次运行输出 JSON 与 Markdown 格式的 judge card，带 SQLite 调用缓存与 CI 退出码门控。需人工标注数据；成对标度修正功能尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- validate 命令对已产出的 verdicts 与人工标注计算一致性指标（无需 LLM 调用）
- correct_pass_rate 按敏感度/特异度修正测试集通过率并给出区间
- 经 YAML + LiteLLM 运行 LLM judge，测量跨次运行的一致性（flip rate、Fleiss kappa）
- 每次运行写出 JSON/Markdown judge card，SQLite 缓存支持断点续跑

## 适用场景

- 评估流水线中检验 LLM judge 与人工标注的一致性
- 用人工标定集修正测试集上被 judge 误差带偏的通过率
- CI 中以 kappa 阈值门控 judge 质量
- 检测同一 judge 多次运行对同一题目判定翻转的频率

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Check whether your LLM judge can be trusted, and correct the scores it produces.**
> L5: Every eval tool asks an LLM for a score. judge-checker tells you whether to believe it.
> L10: > scales, from one annotator or several (`judge-checker validate`), or describe an LLM judge in

## 星数曲线

```mermaid
xychart-beta
    title "Ade-Adeleke/judge-checker 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 21 --> 27
    line [22, 26, 26]
```

2026-12-19 22 → 2026-12-21 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `749baed4ba86` · [字段定义](../../DATASET.md)*
