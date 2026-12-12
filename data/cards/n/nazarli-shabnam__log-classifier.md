# nazarli-shabnam/log-classifier

⭐ 10 · Jupyter Notebook · Apache-2.0 · 推送 2026-04-02 · [GitHub](https://github.com/nazarli-shabnam/log-classifier) · 个人维护

**日志行分类 CLI 工具：将报错日志自动归类以便分诊**

基于 TF-IDF + LogisticRegression 的文本分类工具，将生产环境报错/日志行归入 auth、timeout、config、bug、dependency、rate-limit 六类，用于自动分诊与路由（如转给对应团队或 runbook）。训练数据为仓库自带的标注 CSV，可选合并 Loghub（Linux/Apache）日志并按规则生成标签。训练脚本输出准确率、F1、各类指标与混淆矩阵，并保存 pipeline；分类命令输出类别与置信度；另附 Jupyter notebook 分析正确/错误预测示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六类日志分类：auth/timeout/config/bug/dependency/rate-limit
- TF-IDF + LogisticRegression 文本分类 pipeline
- 可选用 Loghub（Linux/Apache）日志扩充训练数据
- 训练输出准确率、F1、混淆矩阵并保存模型供分类调用

## 适用场景

- 对生产报错日志自动分类并路由到对应团队
- 按类别将日志关联到对应 runbook
- 复现训练并分析模型误分类案例

## 场景标签

 · 领域:运维/机器学习文本分类

## 证据(README 行号)

> L3: Classify production error and log lines into categories for automatic triage and routing (e.g. to the right team or 
> L7: **Model:** TF-IDF + LogisticRegression on message text. Trained on a curated dataset plus optional Loghub logs (Linu

## 星数曲线

```mermaid
xychart-beta
    title "nazarli-shabnam/log-classifier 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `615f95b78e4f` · [字段定义](../../DATASET.md)*
