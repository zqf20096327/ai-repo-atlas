# arsentev-ai/piiranha-alternative-detect-personal-information

⭐ 11 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/arsentev-ai/piiranha-alternative-detect-personal-information) · [官网](https://huggingface.co/arsentev-ai/piiranha-alternative-detect-personal-information) · 个人维护

**面向需处理英文文本的开发者的开源 PII 检测与脱敏模型**

基于 DeBERTa-v3 的 token 分类模型（71M 参数），识别英文文本中 17 类个人数据（含 SECRET、IP_ADDRESS），以类型标签替换实现脱敏，可在文本进入日志、分析系统或 LLM 前处理。以 Hugging Face 权重发布（safetensors），通过 transformers pipeline 加载，长文本用 stride 分窗覆盖。仅支持英文，README 建议与结构化数字的正则模式配合使用，且不应作为唯一合规控制。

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

- 检测 17 类个人数据，含 SECRET 与 IP_ADDRESS 类型
- CPU 运行无需 GPU，长文本支持 stride 重叠分窗
- 代码与权重均为 MIT 许可
- 提供混合脱敏示例脚本，模型与正则模式结果合并

## 适用场景

- 日志与分析管道入库前脱敏用户文本
- 工单系统送第三方 API 或 LLM 前隐藏个人数据
- 与正则模式配合构建混合脱敏流水线

## 场景标签

 · 领域:数据隐私/NLP

## 证据(README 行号)

> L14: **PII Detector is an open token-classification model (DeBERTa-v3, 71M parameters) that finds 17 types of personal d
> L19: - **Small and fast.** 4× smaller and 3.9× faster on CPU than Piiranha-v1 (71M vs 278M parameters, 49.3 vs 12.7 text
> L51: pip install "transformers>=4.56" torch sentencepiece

## 星数曲线

```mermaid
xychart-beta
    title "arsentev-ai/piiranha-alternative-detect-personal-information 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 4 --> 12
    line [5, 11, 11]
```

2026-12-21 5 → 2026-12-25 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6a8bfee3f111` · [字段定义](../../DATASET.md)*
