# AbdullahShiraz/AYUCARE

⭐ 18 · Jupyter Notebook · 推送 2026-12-24 · [GitHub](https://github.com/AbdullahShiraz/AYUCARE) · 个人维护

**症状预测疾病并推荐阿育吠陀药物的 Flask Web 应用**

基于 Flask 的 Web 应用：用户提供症状，由两个决策树模型依次完成疾病预测与阿育吠陀药物推荐。第一个模型以症状-疾病数据集训练，第二个模型以疾病-药物处方数据集训练，数据集文件随仓库提供。依赖 Flask、scikit-learn、pandas、numpy，通过 pip 安装 requirements.txt 后运行 app.py 启动开发服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个决策树模型：症状→疾病预测、疾病→阿育吠陀药物推荐
- Flask Web 应用，本地 5000 端口访问
- 训练数据集随仓库附带

## 适用场景

- 输入症状获取疾病预测结果
- 根据预测疾病查询阿育吠陀药物推荐

## 场景标签

 · 领域:健康/机器学习应用

## 证据(README 行号)

> L2: AYUCARE is a web application that uses machine learning algorithms to detect diseases from symptoms and recommend Ay
> L26: 1. Decision Tree Classifier: This model is trained on a dataset of symptoms and their corresponding diseases. Given

## 星数曲线

```mermaid
xychart-beta
    title "AbdullahShiraz/AYUCARE 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-26 18 → 2026-12-27 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8f60f497decf` · [字段定义](../../DATASET.md)*
