# peloyl/SENTINEL-X

⭐ 6 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/peloyl/SENTINEL-X) · 个人维护

**金融欺诈检测与可解释风控平台：供分析师判别风险**

面向欺诈分析场景的平台：XGBoost 主模型配合逻辑回归基线，时间感知训练与防泄漏预处理，以 PR-AUC 为先的评估并自动选择阈值；SHAP 提供局部与全局解释，YAML 规则引擎加确定性推理（不依赖 LLM 或付费 API）生成混合风险分（0.6 模型 + 0.2 规则 + 0.2 速率，权重可配置但未经验证优化）。5 页 Streamlit 分析师看板，工作流持久化于 SQLite，支持审计导出与 PSI 漂移监控。缺真实数据集时以合成演示数据运行完整流程。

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

- SHAP 局部/全局解释与每次标记的解释输出
- YAML 规则引擎 + 确定性推理，无 LLM、无付费 API
- 混合风险评分：模型/规则/速率可配置加权
- SQLite 持久化分析师工作流、审计导出、PSI 漂移监控

## 适用场景

- 信用卡交易欺诈检测模型训练与评估
- 分析师逐笔调查交易并查看 SHAP 风险贡献
- 内部搭建带审计留痕的风控演示平台

## 场景标签

 · 领域:金融科技/风控

## 证据(README 行号)

> L12: - Time-aware training, leakage-safe preprocessing, Logistic Regression baseline vs XGBoost primary
> L14: - SHAP local/global explanations (kept separate from behavioral evidence)

## 星数曲线

```mermaid
xychart-beta
    title "peloyl/SENTINEL-X 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-02 3 → 2026-12-31 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `bcd034274646` · [字段定义](../../DATASET.md)*
