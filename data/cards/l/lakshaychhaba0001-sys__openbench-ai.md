# lakshaychhaba0001-sys/openbench-ai

⭐ 6 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lakshaychhaba0001-sys/openbench-ai) · 个人维护

**面向开发者的 Python LLM 基准评测工具，带统计显著性检验**

以 Python 包与 openbench CLI 形式提供的 LLM 评测工具：对成对模型做置信区间、McNemar/符号翻转精确检验、多重校正与效应量分析；支持重复运行分离噪声、样本量规划、模型排名、盲测人工偏好收集、LLM 评委位置/长度偏差检测与数据集只读审计。运行时零依赖（仅标准库），报告输出 JSON/Markdown/CSV/HTML 并含溯源信息。初始开发为 AI 辅助，欢迎社区贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 配对比较：bootstrap 置信区间、精确 McNemar 或符号翻转检验、Holm/BH 校正
- openbench preferences 盲测 A/B 人工偏好工作流，含位置偏差与标注者一致性（kappa）
- openbench judge 对 LLM 评委做双向顺序偏差检查与人类一致性比对
- 数据集与运行的只读质量审计：重复项、语料重叠、缺失与完整性检查

## 适用场景

- 判断两个模型在基准上的差距是真实还是噪声
- 规划基准评测需要多少样本量
- 收集并分析人工偏好与 LLM 评委的可靠性
- 审计自建评测数据集的重复与污染问题

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Statistically sound LLM benchmarking in Python: any model, paired comparison and ranking with confidence intervals a
> L48: - **Any model.** `--provider openai_compatible` runs any server with a `/v1/chat/completions` endpoint: vLLM, LM St

## 星数曲线

```mermaid
xychart-beta
    title "lakshaychhaba0001-sys/openbench-ai 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-05 3 → 2026-12-24 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `353adb5c021f` · [字段定义](../../DATASET.md)*
