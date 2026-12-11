# amonzoda-m/chinese-intent-bench

⭐ 17 · Python · 推送 2026-11-28 · [GitHub](https://github.com/amonzoda-m/chinese-intent-bench) · 个人维护 · 中文 README

**中文语音助手意图分类基准：SVM 对比零样本 Qwen3**

基于 MASSIVE 简体中文数据集（60 个意图标签，11,514 训练 / 2,974 测试条）训练字符 n-gram TF-IDF + LinearSVC 分类器，并用固定采样的 117 条测试语句与本地零样本 Qwen3 4B 做同集对比，输出准确率、macro-F1 与逐条预测 CSV，附带错误案例分析（如 calendar_set/calendar_query 混淆）。训练与推理均在 CPU 上运行，数据下载校验 SHA-256。面向需要复现该中文意图分类实验的开发者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 字符 1–3 gram + LinearSVC 基线（测试集准确率 83.76%）
- 与本地 Ollama 运行的 Qwen3 4B 零样本在同一 117 条样本上对比
- 结果含逐条预测 CSV，便于错误归因
- 数据下载校验 SHA-256，使用 MASSIVE 原始划分

## 适用场景

- 复现中文语音助手意图分类基线实验
- 对比传统分类器与零样本 LLM 在意图识别上的差异
- 分析两类模型在具体语句上的错误模式

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Train and evaluate a lightweight classifier for Simplified Chinese voice-assistant commands. A phrase such as `帮我叫一辆
> L7: The experiment asks whether short character sequences help a linear classifier recognize intent. A second experiment
> L46: python compare_qwen.py

## 星数曲线

```mermaid
xychart-beta
    title "amonzoda-m/chinese-intent-bench 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-10", "2026-12-11"]
    y-axis "stars" 7 --> 18
    line [8, 16, 17, 17]
```

2026-11-29 8 → 2026-12-11 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `3eae0ff648f3` · [字段定义](../../DATASET.md)*
